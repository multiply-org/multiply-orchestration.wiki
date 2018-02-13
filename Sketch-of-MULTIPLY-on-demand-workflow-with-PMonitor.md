There are two example implementation sketches of how the diagram of MULTIPLY components can be translated to a workflow. The runnable example is deployed in cvop@calvalus-processing2:multiply-inst/ . It is maintained in [git@github.com:bcdev/calvalus-instances.git](git@github.com:bcdev/calvalus-instances.git) in branch multiply (see README.md for instructions).

The first implementation assumes that there are only the shown dependencies between the components. Then, there is one step per module, every module is called only once for the complete request, producing the necessary set of outputs that is input to subsequent modules.

The example parameter file is summer-tsm.parameters .

***

    # The following parameters mainly determine a Multiply on-demand request.
    # There may be more parameters, in particular specific parameters for certain steps.
    
    request_name='summer tsm'
    
    output_variables='tsm,chl'
    
    temporal_start='2017-06-01'
    temporal_stop='2017-06-30'
    temporal_step='10'
    
    spatial_region_name='Germany'
    spatial_region_wkt='POLYGON((5.98865807458 47.3024876979,5.98865807458 54.983104153115,15.0169958839 54.983104153115,15.0169958839 47.3024876979,5.98865807458 47.3024876979))'
    
    input_type_medium_resolution_optical='S3_OL_1_EFR'
    input_type_high_resolution_optical='S2_L1C'
    input_type_sar='S1_SLC'
    
    auxdata_types='t2m,sp,tco3,tcwv,sst,msl,p58,p55,tcw'
    priors='priors123'
    forward_model='forwardmodel456'

***

The parameter file is provided to each step that selects the relevant parameters for its task. Other task-specific parameters can be added. In the first implementation only the name of the request is really used by the workflow definition.

The workflow definition file is multiply1.py .

***

    !/usr/bin/env python
    __author__ = 'martin'
    
    from pmonitor import PMonitor
    
    parameter_file = 'summer-tsm.parameters'
    
    execfile(parameter_file)  # sets request_name and other parameters
    data_dir = '/data/' + request_name.replace(' ', '_')
    
    input_data = data_dir + '/' + 'inputs'
    priors = data_dir + '/' + 'priors'
    bb_albeos = data_dir + '/' + 'albeos'
    brdf_desc = data_dir + '/' + 'brdfs'
    sdr_data = data_dir + '/' + 'sdrs'
    grd_sar_data = data_dir + '/' + 'sargrds'
    cres_biophys_output = data_dir + '/' + 'cresbiophys'
    forward_operator_emulators = data_dir + '/' + 'forwardemuls'
    hres_biophys_output = data_dir + '/' + 'hresbiophys'
    postprocessed_output = data_dir + '/' + 'postpro'
    
    pm = PMonitor(request='multiply1',
                  types=[('data_access.py',2), ('priorengine.py',2), ('cres_prepro.py',2),
                         ('hres_prepro.py',2), ('sar__prepro.py',2), ('hres_engine.py',2),
                         ('cres_engine.py',2), ('postprocess.py',2)],
                  hosts=[('localhost',12)],
                  inputs=['none', forward_operator_emulators],
                  logdir='log',
                  simulation=True)
    
    pm.execute('data_access.py', ['none'], [input_data], parameters=[parameter_file])
    
    pm.execute('priorengine.py', [input_data], [priors], parameters=[parameter_file])
    pm.execute('cres_prepro.py', [input_data], [bb_albeos, brdf_desc], parameters=[parameter_file])
    pm.execute('hres_prepro.py', [input_data], [sdr_data], parameters=[parameter_file])
    pm.execute('sar_preproc.py', [input_data], [grd_sar_data], parameters=[parameter_file])
    
    pm.execute('cres_eninge.py', [bb_albeos, priors], [cres_biophys_output], parameters=[parameter_file])
    pm.execute('hres_engine.py',
               [sdr_data, grd_sar_data, brdf_desc, priors, forward_operator_emulators],
               [hres_biophys_output],
               parameters=[parameter_file])
    
    pm.execute('postprocess.py', [hres_biophys_output], [postprocessed_output], parameters=[parameter_file])
    
    pm.wait_for_completion()

***

It declares a set of symbolic pre- and post-conditions and a set of steps with these conditions and the parameter file (name) as additional parameter. You may read the pre- and post-conditions as directories with the respective data in them.

Running the file executes the steps listed in multiply1.report .

***

    data_access.py summer-tsm.parameters none /data/summer_tsm/inputs
    cres_prepro.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/albeos /data/summer_tsm/brdfs
    sar_preproc.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/sargrds
    priorengine.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/priors
    cres_eninge.py summer-tsm.parameters /data/summer_tsm/albeos /data/summer_tsm/priors /data/summer_tsm/cresbiophys
    hres_prepro.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/sdrs
    hres_engine.py summer-tsm.parameters /data/summer_tsm/sdrs /data/summer_tsm/sargrds /data/summer_tsm/brdfs /data/summer_tsm/priors /data/summer_tsm/forwardemuls /data/summer_tsm/hresbiophys
    postprocess.py summer-tsm.parameters /data/summer_tsm/hresbiophys /data/summer_tsm/postpro

***

Note that concurrency is not visible in the report but all steps with fulfilled pre-conditions are executed concurrently. Examples are all the pre-processing steps after data access is done. Other steps have to wait for their pre-conditions to become fulfilled. Examples are the inference steps. 

The second implementation assumes that there is a mutual cyclic dependency between prior computation and inference steps where the inference step provides update information for the priors. After an inference step the priors for the next period are computed for the next inference step, and so on.

The workflow definition file is multiply2.py .

***

    #!/usr/bin/env python
    __author__ = 'martin'
    
    import datetime
    from pmonitor import PMonitor
    
    parameter_file = 'summer-tsm.parameters'
    
    execfile(parameter_file)  # sets request_name and other parameters
    start = datetime.datetime.strptime(temporal_start, '%Y-%m-%d')
    stop = datetime.datetime.strptime(temporal_stop, '%Y-%m-%d')
    step = datetime.timedelta(days=int(temporal_step))
    data_dir = '/data/' + request_name.replace(' ', '_')
    
    input_data = data_dir + '/' + 'inputs'
    priors = data_dir + '/' + 'priors'
    bb_albeos = data_dir + '/' + 'albeos'
    brdf_desc = data_dir + '/' + 'brdfs'
    sdr_data = data_dir + '/' + 'sdrs'
    grd_sar_data = data_dir + '/' + 'sargrds'
    cres_biophys_output = data_dir + '/' + 'cresbiophys'
    forward_emulators = data_dir + '/' + 'forwardemuls'
    hres_biophys_output = data_dir + '/' + 'hresbiophys'
    postprocessed_output = data_dir + '/' + 'postpro'
    
    pm = PMonitor(request='multiply2',
                  types=[('access_data.py',2), ('make_priors.py',2), ('prepro_cres.py',2),
                         ('prepro_hres.py',2), ('prepro_sar_.py',2), ('infer__hres.py',2),
                         ('infer__cres.py',2), ('postprocess.py',2)],
                  hosts=[('localhost',12)],
                  inputs=['none', forward_emulators],
                  logdir='log',
                  simulation=True)
    
    pm.execute('access_data.py', ['none'], [input_data], parameters=[parameter_file])
    
    pm.execute('prepro_cres.py', [input_data], [bb_albeos, brdf_desc], parameters=[parameter_file])
    pm.execute('prepro_hres.py', [input_data], [sdr_data], parameters=[parameter_file])
    pm.execute('prepro_sar_.py', [input_data], [grd_sar_data], parameters=[parameter_file])
    
    cursor = start
    updated_priors = 'none'
    while cursor <= stop:
        date = datetime.datetime.strftime(cursor, '%Y-%m-%d')
        current_priors = priors + '/' + date
        pm.execute('make_priors.py', [input_data, updated_priors], [current_priors], parameters=[parameter_file, date])
        updated_priors = priors + '-update/' + date
        pm.execute('infer__hres.py',
                   [current_priors, brdf_desc, forward_emulators, sdr_data, grd_sar_data],
                   [hres_biophys_output, updated_priors],
                   parameters=[parameter_file, date])
        pm.execute('infer__cres.py',
                   [current_priors, bb_albeos],
                   [cres_biophys_output],
                   parameters=[parameter_file, date])
        cursor += step
    
    pm.execute('postprocess.py', [hres_biophys_output], [postprocessed_output], parameters=[parameter_file])
    
    pm.wait_for_completion()

***

The difference is the loop over periods for prior processing and inference engine steps. We assume that the inference engine step extends its main output in every step (e.g. by adding something to the output directory). The final post-processing step waits for all the outputs and processes the complete set in one step.

Running the file executes the steps listed in multiply1.report .

***

    access_data.py summer-tsm.parameters none /data/summer_tsm/inputs
    prepro_cres.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/albeos /data/summer_tsm/brdfs
    prepro_hres.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/sdrs
    prepro_sar_.py summer-tsm.parameters /data/summer_tsm/inputs /data/summer_tsm/sargrds
    make_priors.py summer-tsm.parameters 2017-06-01 /data/summer_tsm/inputs none /data/summer_tsm/priors/2017-06-01
    infer__hres.py summer-tsm.parameters 2017-06-01 /data/summer_tsm/priors/2017-06-01 /data/summer_tsm/brdfs /data/summer_tsm/forwardemuls /data/summer_tsm/sdrs /data/summer_tsm/sargrds /data/summer_tsm/hresbiophys /data/summer_tsm/priors-update/2017-06-01
    infer__cres.py summer-tsm.parameters 2017-06-01 /data/summer_tsm/priors/2017-06-01 /data/summer_tsm/albeos /data/summer_tsm/cresbiophys
    make_priors.py summer-tsm.parameters 2017-06-11 /data/summer_tsm/inputs /data/summer_tsm/priors-update/2017-06-01 /data/summer_tsm/priors/2017-06-11
    infer__hres.py summer-tsm.parameters 2017-06-11 /data/summer_tsm/priors/2017-06-11 /data/summer_tsm/brdfs /data/summer_tsm/forwardemuls /data/summer_tsm/sdrs /data/summer_tsm/sargrds /data/summer_tsm/hresbiophys /data/summer_tsm/priors-update/2017-06-11
    infer__cres.py summer-tsm.parameters 2017-06-11 /data/summer_tsm/priors/2017-06-11 /data/summer_tsm/albeos /data/summer_tsm/cresbiophys
    make_priors.py summer-tsm.parameters 2017-06-21 /data/summer_tsm/inputs /data/summer_tsm/priors-update/2017-06-11 /data/summer_tsm/priors/2017-06-21
    infer__hres.py summer-tsm.parameters 2017-06-21 /data/summer_tsm/priors/2017-06-21 /data/summer_tsm/brdfs /data/summer_tsm/forwardemuls /data/summer_tsm/sdrs /data/summer_tsm/sargrds /data/summer_tsm/hresbiophys /data/summer_tsm/priors-update/2017-06-21
    infer__cres.py summer-tsm.parameters 2017-06-21 /data/summer_tsm/priors/2017-06-21 /data/summer_tsm/albeos /data/summer_tsm/cresbiophys
    postprocess.py summer-tsm.parameters /data/summer_tsm/hresbiophys /data/summer_tsm/postpro

***

Note how the later make_prior.py steps get the priors-update of the previous infer_hres.py steps.