This page contains the **option combinations for the sampler, store and authentication configurations**. 

- Each table(s) contains a list of plugin-specific options and their combinations.
- Each option and combination are the test cases in which we wish to test within a testing infrastructure (i.e. Jenkins, Github, ldms-test, etc.) 
- For every table without a specified **"Results"** column, please input a **F, P, XF or I** for each test case/assertion result, respectively.
- All bolded text in the tables should be tested as **expected failures** (e.g. **Xfail**)
- All highlighted plugins (in blue) are links to the manpage or source code related to that plugin.

# Samplers 
* **Tested By**: make installcheck, SNL jenkins

## [app_sampler](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_app_sampler.man)
| Options                                                        | Assertion | Results | Description |
|----------------------------------------------------------------|-----------|---------|-------------|
| stream=\<STREAM_NAME\>                                         |           |         |             |
| metrics=\<METRICS\>                                            |           |         |             |
| cfg_file=\<PATH\>                                              |           |         |             |
| stream=\<STREAM_NAME\>; metrics=\<METRICS\>                    |           |         |             |
| stream=\<STREAM_NAME\>; cfg_file=\<PATH\>                      |           |         |             |
| metrics=\<METRICS\>; cfg_file=\<PATH\>                         |           |         |             |
| stream=\<STREAM_NAME\>; metrics=\<METRICS\>; cfg_file=\<PATH\> |           |         |             |
| Default values for all (not set)                               |           |         |             |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [appinfo](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/appinfo.c)
| Options for \<metric type\>                                                      | Assertion | Results | Description  |
|----------------------------------------------------------------------------------|-----------|---------|--------------|
| metrics=\<metric name\>:appname                                                  |           |         |              |
| metrics=\<metric name\>:jobid                                                    |           |         |              |
| metrics=\<metric name\>:username                                                 |           |         |              |
| metrics=\<metric name\>:appname, \<metric name\>:jobid                           |           |         |              |
| metrics=\<metric name\>:appname, \<metric name\>:username                        |           |         |              |
| metrics=\<metric name\>:jobid, \<metric name\>:username                          |           |         |              |
| metrics=\<metric name\>:appname, \<metric name\>:jobid, \<metric name\>:username |           |         |              |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [aries_mmr](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/aries_mmr/Plugin_aries_mmr.man) 
| Options                | Assertion | Results | Description  |
|------------------------|-----------|---------|--------------|
| aries_rtr_id=\<rtrid\> |           |         |              |
| Default (not set)      |           |         |              |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 
## array_example
* TODO 

## [clock](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_clock.man)
* This samlper uses the sampler_base base class configuration attributes. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [cray_power_sampler](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/cray_power_sampler.c)

| Options                                                      | hfinterval=200000; hfcount=500 | hfinterval=150000; hfcount=900 | Assertion | Description |
|--------------------------------------------------------------|--------------------------------|--------------------------------|-----------|-------------|
| hfinterval=\<hfinterval\>(microsec)                          |                                |                                |           |             |
| hfcount=\<hfcount\>                                          |                                |                                |           |             |
| with_jobid=(0\|1)                                            | n/a                            | n/a                            |           |             |
| hfinterval=\<hfinterval\>; hfcount=\<hfcount\>               |                                |                                |           |             |
| hfinterval=\<hfinterval\>; with_jobid=0                      |                                |                                |           |             |
| hfinterval=\<hfinterval\>; with_jobid=1                      |                                |                                |           |             |
| hfcount=\<hfcount\>; with_jobid=0                            |                                |                                |           |             |
| hfcount=\<hfcount\>; with_jobid=1                            |                                |                                |           |             |
| hfinterval=\<hfinterval\>; hfcount=\<hfcount\>; with_jobid=0 |                                |                                |           |             |
| hfinterval=\<hfinterval\>; hfcount=\<hfcount\>; with_jobid=1 |                                |                                |           |             |
| Default (nothing set)                                        | n/a                            | n/a                            |           |             |

* _Where each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [cray_system_sampler](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_cray_system_sampler_variants.man)
### cray_gemini_r_sampler

| Options ```<namespace>```                   | hsn_metrics_type=0; off_```<namespace>```=0 | hsn_metrics_type=1; off_```<namespace>```=0 | hsn_metrics_type=2; off_```<namespace>```=0 | hsn_metrics_type=0; off_```<namespace>```=1 | hsn_metrics_type=1; off_```<namespace>```=1 | hsn_metrics_type=2; off_```<namespace>```=1 | Assertion | Description |
|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|-----------|-------------|
| hsn                                         |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| vmstat                                      |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| loadavg                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| current_freemem                             |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| kgnilnd                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| procnetdev                                  |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| lustre (if built with --enable-lustre       |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| nvidia (if built with --enable-cray_nvidia) |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| Default                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |

* _Where each option ending in \";" is set in the configuration file and ```<namespace>``` is the namespace options listed in the first column_
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### cray_aries_r_sampler
| Options ```<namespace>```                   | hsn_metrics_type=0; off_```<namespace>```=0 | hsn_metrics_type=1; off_```<namespace>```=0 | hsn_metrics_type=2; off_```<namespace>```=0 | hsn_metrics_type=0; off_```<namespace>```=1 | hsn_metrics_type=1; off_```<namespace>```=1 | hsn_metrics_type=2; off_```<namespace>```=1 | Assertion | Description |
|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|-----------|-------------|
| hsn                                         |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| vmstat                                      |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| loadavg                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| current_freemem                             |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| kgnilnd                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| procnetdev                                  |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| lustre (if built with --enable-lustre       |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| nvidia (if built with --enable-cray_nvidia) |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| energy                                      |                                             |                                             |                                             |                                             |                                             |                                             |           |             |
| Default                                     |                                             |                                             |                                             |                                             |                                             |                                             |           |             |

* _Where each option ending in \";" is set in the configuration file and ```<namespace>``` is the namespace options listed in the first column_
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [dstat](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/dstat/Plugin_dstat.man)
| Options ```<bool>```         | io=0 | stat=0 | statm=0 | mmalloc=0 | fd=0 | io=1 | stat=1 | statm=1 | mmalloc=1 | fd=1 | Assertion | Description |
|------------------------------|------|--------|---------|-----------|------|------|--------|---------|-----------|------|-----------|-------------|
| io                           |      |        |         |           | n/a  |      |        |         |           | n/a  |           |             |
| stat                         |      |        |         |           | n/a  |      |        |         |           | n/a  |           |             |
| statm                        |      |        |         |           | n/a  |      |        |         |           | n/a  |           |             |
| mmalloc                      |      |        |         |           | n/a  |      |        |         |           | n/a  |           |             |
| fd                           |      |        |         |           |      |      |        |         |           |      |           |             |
| io; stat                     |      |        |         |           |      |      |        |         |           |      |           |             |
| io; statm                    |      |        |         |           |      |      |        |         |           |      |           |             |
| io; mmalloc                  |      |        |         |           |      |      |        |         |           |      |           |             |
| io; fd                       |      |        |         |           |      |      |        |         |           |      |           |             |
| stat; statm                  |      |        |         |           |      |      |        |         |           |      |           |             |
| stat; mmalloc                |      |        |         |           |      |      |        |         |           |      |           |             |
| stat; fd                     |      |        |         |           |      |      |        |         |           |      |           |             |
| statm; mmalloc               |      |        |         |           |      |      |        |         |           |      |           |             |
| statm; fd                    |      |        |         |           |      |      |        |         |           |      |           |             |
| mmalloc; fd                  |      |        |         |           |      |      |        |         |           |      |           |             |
| io; stat; statm              |      |        |         |           |      |      |        |         |           |      |           |             |
| io; stat; mmalloc            |      |        |         |           |      |      |        |         |           |      |           |             |
| io; stat; fd                 |      |        |         |           |      |      |        |         |           |      |           |             |
| io; statm; mmalloc           |      |        |         |           |      |      |        |         |           |      |           |             |
| io; statm; fd                |      |        |         |           |      |      |        |         |           |      |           |             |
| io; mmalloc; fd              |      |        |         |           |      |      |        |         |           |      |           |             |
| stat; statm; mmalloc         |      |        |         |           |      |      |        |         |           |      |           |             |
| stat; statm; fd              |      |        |         |           |      |      |        |         |           |      |           |             |
| statm; mmalloc; fd           |      |        |         |           |      |      |        |         |           |      |           |             |
| io; stat; statm; mmalloc; fd |      |        |         |           |      |      |        |         |           |      |           |             |

* _Where the different combinations of options (io, stat, statm, malloc, and fd) are listed in the first column for each row. Since they are all boolean values, the rest of the columns contains the options of 0 (f, F, n, N) and 1 (t, T, y, Y)._
* _Each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [edac](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/llnl/Plugin_edac.man)
| Options               | max_mc=2 | max_csrow=4 | Assertion | Description |
|-----------------------|----------|-------------|-----------|-------------|
| max_csrow=<max_csrow> |          |             |           |             |
| max_mc=<max_mc>       |          |             |           |             |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [filesingle](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/filesingle/Plugin_filesingle.man)
| Options \[timing\]                  | Assertion | Results | Description  |
|-------------------------------------|-----------|---------|--------------|
| conf=<metric_definitions> timing=0  |           |         |              |
| conf=<metric_definitions> timing=2  |           |         |              |
| conf=<metric_definitions> timing=5  |           |         |              |
| conf=<metric_definitions> timing=10 |           |         |              |
| Default ([timing] not set)          |           |         |              |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [generic_sampler](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/generic_sampler.c)
| Options                                 | Assertion | Results | Description  |
|-----------------------------------------|-----------|---------|--------------|
| path=\<path\>                           |           |         |              |
| mx=M1:T1                                |           |         |              |
| mx=M1:T1, M2:T2                         |           |         |              |
| path; mx=M1:T1                          |           |         |              |
| path; mx=M2:T2                          |           |         |              |
| Default (no options set in config file) |           |         |              |

* _Where each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [grp_test (i.e. setgroup)](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldmsd_setgroup.man)
| setgroup_add                          | setgroup_mod=```<interval, offset>``` | setgroup_rm | set_group_ins | producer=```<PRODUCER>``` | interval=10000000 | interval=15000000 | interval=20000000 usec | Assertion | Description |
|---------------------------------------|---------------------------------------|-------------|---------------|---------------------------|-------------------|-------------------|------------------------|-----------|-------------|
| producer                              |                                       |             |               |                           |                   |                   |                        |           |             |
| interval                              |                                       |             |               |                           |                   |                   |                        |           |             |
| offset=1000000                        |                                       |             |               |                           |                   |                   |                        |           |             |
| producer; interval                    |                                       |             |               |                           |                   |                   |                        |           |             |
| producer; offset=1000000              |                                       |             |               |                           |                   |                   |                        |           |             |
| interval; offset=100000               |                                       |             |               |                           |                   |                   |                        |           |             |
| producer; interval; offset=1000000    |                                       |             |               |                           |                   |                   |                        |           |             |
| setgroup_mod=```<interval, offset>``` |                                       |             |               |                           |                   |                   |                        |           |             |
| setgroup_rm                           |                                       |             |               |                           |                   |                   |                        |           |             |
| set_group_ins                         |                                       |             |               |                           |                   |                   |                        |           |             |
| Default (nothing set)                 |                                       |             |               |                           |                   |                   |                        |           |             |
* _Where each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [hello_sampler](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/hello_stream/Plugin_hello_sampler.man)
* There are no options for this sampler other than the base class configuration attributes. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [ibm_occ](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/ibm_occ/ibm_occ.c)
* TODO 

## [ibnet](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/ibnet/Plugin_ibnet.man)
| Options                                         | port-number=```<num>``` | millis=```<millisecond timeout>``` | timing=```<bool>``` | node-name-map=```<nmap>``` | metric-conf=port_query_time | metric-conf=port_query_offset | metric-conf=ib_query_time | metric-conf=port_data_process_time | Assertion | Description |
|-------------------------------------------------|-------------------------|------------------------------------|---------------------|----------------------------|-----------------------------|-------------------------------|---------------------------|------------------------------------|-----------|-------------|
| port-number=```<num>```                         |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis=```<millisecond timeout>```              |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| timing=```<bool>```                             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| node-name-map=```<nnmap>```                     |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| metric-conf=```<metricfile>```                  |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; millis                             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; timing                             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; node-name-map                      |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; metric-conf                        |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis; timing                                  |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis, node-name-map                           |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis, metric-conf                             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| timing; nod-name-map                            |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| timing; metric-conf                             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| node-name-map; metric-conf                      |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; millis; timing                     |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; millis;  node-name-map             |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; millis; metric-conf                |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis; timing; node-name-map                   |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| millis; timing; metric-conf                     |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| timing; node-name-map; metric-conf              |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| port-number; timing; node-name-map; metric-conf |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |
| Default                                         |                         |                                    |                     |                            |                             |                               |                           |                                    |           |             |

* _Where each option ending in \";\" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [kgnilnd](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/kgnilnd/Plugin_kgnilnd.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class.  Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [job_info](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/job_info/jobinfo.c)
* There are no options (or man page) specific to this sampler. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [lnet_stats](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_lnet_stats.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [loadavg](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/loadavg/Plugin_loadavg.man)
| Options metrics=```<mlist>```                                            | force_integer | Default (no force_integer) | Assertion | Description |
|--------------------------------------------------------------------------|---------------|----------------------------|-----------|-------------|
| load1min                                                                 |               |                            |           |             |
| load5min                                                                 |               |                            |           |             |
| load15min                                                                |               |                            |           |             |
| runnable                                                                 |               |                            |           |             |
| scheduling_entities                                                      |               |                            |           |             |
| newest_pid                                                               |               |                            |           |             |
| load1min, load5min                                                       |               |                            |           |             |
| load1min, load15min                                                      |               |                            |           |             |
| load1min, runnable                                                       |               |                            |           |             |
| load1min, newest_pid                                                     |               |                            |           |             |
| load1min, newest_pid                                                     |               |                            |           |             |
| load5min, load15min                                                      |               |                            |           |             |
| load5min, runnable                                                       |               |                            |           |             |
| load5min, scheduling_entities                                            |               |                            |           |             |
| load5min, newest_pid                                                     |               |                            |           |             |
| load15min, runnable                                                      |               |                            |           |             |
| load15min, scheduling_entities                                           |               |                            |           |             |
| load15min, newest_pid                                                    |               |                            |           |             |
| runnable, scheduling_entities                                            |               |                            |           |             |
| runnable, newest_pid                                                     |               |                            |           |             |
| scheduling_entities, newest_pid                                          |               |                            |           |             |
| load1min, load5min, load15min                                            |               |                            |           |             |
| load1min, load5min, runnable                                             |               |                            |           |             |
| load1min, load5min, scheduling_entities                                  |               |                            |           |             |
| load1min, load5min, newest_pid                                           |               |                            |           |             |
| load5min, load15min, runnable                                            |               |                            |           |             |
| load5min, load15min, scheduling_entities                                 |               |                            |           |             |
| load5min, load15min, newest_pid                                          |               |                            |           |             |
| load15min, runnable, scheduling_entities                                 |               |                            |           |             |
| load15min, runnable, newest_pid                                          |               |                            |           |             |
| runnable, scheduling_entities, newest_pid                                |               |                            |           |             |
| load1min, load5min, load15min, runnable                                  |               |                            |           |             |
| load1min, load5min, load15min, scheduling_entities                       |               |                            |           |             |
| load1min, load5min, load15min, newest_pid                                |               |                            |           |             |
| load5min, load15min, runnable, scheduling_entities                       |               |                            |           |             |
| load5min, load15min, runnable, newest_pid                                |               |                            |           |             |
| load15min, runnable, scheduling_entities, newest_pid                     |               |                            |           |             |
| load1min, load5min, load15min, runnable, scheduling_entities             |               |                            |           |             |
| load1min, load5min, load15min, runnable, newest_pid                      |               |                            |           |             |
| load5min, load15min, runnable, scheduling_entities, newest_pid           |               |                            |           |             |
| load1min, load5min, load15min, runnable, scheduling_entities, newest_pid |               |                            |           |             |
| Default (all enabled)                                                    |               |                            |           |             |

* _Where each combination in the "Option" column is a list set to ```<mlist>```. Please see select the link associated with the sampler name for more information._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [lustre2_client](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_lustre2_client.man)
| Options                                                                | Assertion | Results | Description |
|------------------------------------------------------------------------|-----------|---------|-------------|
| osc_path =\<oscpath\>                                                  |           |         |             |
| mdc_path =\<mdcpath\>                                                  |           |         |             |
| llite_path =\<llitepath\>                                              |           |         |             |
| osc_path =\<oscpath\>; mdc_path=\<mdcpath\>                            |           |         |             |
| osc_path =\<oscpath\>; llite_path =\<llitepath\>                       |           |         |             |
| mdc_path =\<mdcpath\>; llite_path =\<llitepath\>                       |           |         |             |
| osc_path =\<oscpath\>; mdc_path=\<mdcpath\>; llite_path =\<llitepath\> |           |         |             |
| Default (no path is set in config file)                                |           |         |             |

* _Where each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## llnl-lustre-*
* TODO

## [meminfo](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/meminfo/Plugin_meminfo.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [msr_interlagos](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_msr_interlagos.man)
* **This sampler is retired and used for experimental purposes.**

| Options                                                                | L3_CACHE_MISSES | DCT_RD_TOT | RW_DRAM_EXT | RW_DRAM_INT | TOT_CYC | TOT_INS | L1_DCM | RETIRED_FLOPS | VEC_INS | TLB_DM | maxcore | Assertion |
|------------------------------------------------------------------------|-----------------|------------|-------------|-------------|---------|---------|--------|---------------|---------|--------|---------|-----------|
| initialize                                                             |                 |            |             |             |         |         |        |               |         |        |         |           |
| add (metricname=```<name>```)                                          |                 |            |             |             |         |         |        |               |         |        |         |           |
| add; add - (x2)                                                        |                 |            |             |             |         |         |        |               |         |        |         |           |
| finalize                                                               |                 |            |             |             |         |         |        |               |         |        |         |           |
| halt (metricname=```<name>```)                                         |                 |            |             |             |         |         |        |               |         |        |         |           |
| continue (metricname=```<name>```)                                     |                 |            |             |             |         |         |        |               |         |        |         |           |
| reassign (oldmetricname=```<oldname>``` newmetricname=```<newname>```) |                 |            |             |             |         |         |        |               |         |        |         |           |
| rewrite (metricname=```<name>```)                                      |                 |            |             |             |         |         |        |               |         |        |         |           |
| halt; continue; reassign                                               |                 |            |             |             |         |         |        |               |         |        |         |           |
| halt; continue; rewrite                                                |                 |            |             |             |         |         |        |               |         |        |         |           |
| halt; continue; reassign; rewrite                                      |                 |            |             |             |         |         |        |               |         |        |         |           |
| reassign; rewrite                                                      |                 |            |             |             |         |         |        |               |         |        |         |           |
| ls                                                                     |                 |            |             |             |         |         |        |               |         |        |         |           |
| Default                                                                |                 |            |             |             |         |         |        |               |         |        |         |           |

* _Where the first row from columns 1-10 are the metricname=```<name>``` options and ```<maxcore>``` needs to be >= the actual number of cores. Please see select the link associated with the sampler name for more information._
_* Each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [opa2](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_opa2.man)
| Options                            | Assertion | Results | Description |
|------------------------------------|-----------|---------|-------------|
| ports=<portlist>                   |           |         |             |
| ports=<portlist> (2x port numbers) |           |         |             |
| ports=<portlist> (3x port numbers) |           |         |             |
| Default (not set in config file)   |           |         |             |
* _Where ```<portlist>``` is a comma separated list of ca_name.portnum. Default is '*'._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [papi_sampler](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_papi_sampler.man)
| Options                              | Assertion | Results | Description  |
|--------------------------------------|-----------|---------|--------------|
| stream=STREAM                        |           |         |              |
| stream(default) ; job_expiry=30sec   |           |         |              |
| stream(default); job_expiry=90sec    |           |         |              |
| stream(default); job_expiry=120sec   |           |         |              |
| stream=STREAM; job_expiry=30sec      |           |         |              |
| stream=STREAM; job_expiry=90sec      |           |         |              |
| stream=STREAM; job_expiry=120sec     |           |         |              |
| stream(default); job_expiry(default) |           |         |              |

* _Where each option ending in \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [perfevent](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_perfevent.man)
* **This sampler is retired and used for experimental purposes.**

Below are 6 tables each with their own option combinations depending on the ```id=<int>``` configuration.
To better understand these option tables, it is highly encouraged to read through the [sampler manpage](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_perfevent.man)
| Options action=add; id=0       | type=0 | type=1 | type=2 | type=3 | type=4 | type=5 | type=6 | type=7 | type=8 | type=9 | action=init | action=ls | action=del metricname=\<string\> | Assertion(s) |
|--------------------------------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|-------------|-----------|----------------------------------|--------------|
| action=init                    |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| action=ls                      |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| action=del metricname=<string> |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=0 and cpu=-1               |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=0 and cpu>= 0              |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid>0 and cpu>=0               |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=-1 and cpu>=0              |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=-1 and cpu=-1              |        |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

| Options action=add; id=1       | type=0 | type=1 | type=2 | type=3 | type=4 | type=5 | type=6 | type=7 | type=8 | action=init | action=ls | action=del metricname=\<string\> | Assertion(s) |
|--------------------------------|--------|--------|--------|--------|--------|--------|--------|--------|--------|-------------|-----------|----------------------------------|--------------|
| action=init                    |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| action=ls                      |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| action=del metricname=<string> |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=0 and cpu=-1               |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=0 and cpu>= 0              |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid>0 and cpu>=0               |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=-1 and cpu>=0              |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
| pid=-1 and cpu=-1              |        |        |        |        |        |        |        |        |        |             |           |                                  |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

| Options action=add; id=2       | action=init | action=ls | action=del metricname=\<string\> | Assertion(s) |
|--------------------------------|-------------|-----------|----------------------------------|--------------|
| action=init                    |             |           |                                  |              |
| action=ls                      |             |           |                                  |              |
| action=del metricname=<string> |             |           |                                  |              |
| pid=0 and cpu=-1               |             |           |                                  |              |
| pid=0 and cpu>= 0              |             |           |                                  |              |
| pid>0 and cpu>=0               |             |           |                                  |              |
| pid=-1 and cpu>=0              |             |           |                                  |              |
| pid=-1 and cpu=-1              |             |           |                                  |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

| Options action=add; id=3         | action=init | action=ls | action=del metricname=\<string\> | pid=0 and cpu=-1 | pid=0 and cpu>= 0 | pid>0 and cpu>=0 | pid=-1 and cpu>=0 | pid=-1 and cpu=-1 | Assertion |
|----------------------------------|-------------|-----------|----------------------------------|------------------|-------------------|------------------|-------------------|-------------------|-----------|
| (0)\|(0<<8)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (1)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (2)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (3)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (4)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (5)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (6)\|(0<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (0)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (0)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (0)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (0)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (1)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (1)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (1)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (1)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (2)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (2)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (2)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (2)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (3)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (3)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (3)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (3)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (4)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (4)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (4)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (4)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (5)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (5)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (5)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (5)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (6)\|(1<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (6)\|(2<<1)\|(0<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (6)\|(1<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| (6)\|(2<<1)\|(1<<16)             |             |           |                                  |                  |                   |                  |                   |                   |           |
| action=init                      |             |           |                                  |                  |                   |                  |                   |                   |           |
| action=ls                        |             |           |                                  |                  |                   |                  |                   |                   |           |
| action=del metricname=\<string\> |             |           |                                  |                  |                   |                  |                   |                   |           |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

| Options action=add; id=4 add "raw" id value | action=init | action=ls | action=del metricname=\<string\> | Assertion(s) |
|---------------------------------------------|-------------|-----------|----------------------------------|--------------|
| action=init                                 |             |           |                                  |              |
| action=ls                                   |             |           |                                  |              |
| action=del metricname=<string>              |             |           |                                  |              |
| pid=0 and cpu=-1                            |             |           |                                  |              |
| pid=0 and cpu>= 0                           |             |           |                                  |              |
| pid>0 and cpu>=0                            |             |           |                                  |              |
| pid=-1 and cpu>=0                           |             |           |                                  |              |
| pid=-1 and cpu=-1                           |             |           |                                  |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

| Options action=add; id=5       | action=init | action=ls | action=del metricname=\<string\> | Assertion(s) |
|--------------------------------|-------------|-----------|----------------------------------|--------------|
| action=init                    |             |           |                                  |              |
| action=ls                      |             |           |                                  |              |
| action=del metricname=<string> |             |           |                                  |              |
| pid=0 and cpu=-1               |             |           |                                  |              |
| pid=0 and cpu>= 0              |             |           |                                  |              |
| pid>0 and cpu>=0               |             |           |                                  |              |
| pid=-1 and cpu>=0              |             |           |                                  |              |
| pid=-1 and cpu=-1              |             |           |                                  |              |
* **Total Assertions of perfevent:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [procdiskstats](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_procdiskstats.man)
* **This sampler is retired and used for experimental purposes.**

| Options             | Assertion | Results | Description  |
|---------------------|-----------|---------|--------------|
| devices=\<devices\> |           |         |              |
| devices=default     |           |         |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [procinterrupts](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/procinterrupts/Plugin_procinterrupts.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [procnfs](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_procnfs.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.

## [procstat](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/procstat/Plugin_procstat.man)
| Options         | Assertion | Results | Description  |
|-----------------|-----------|---------|--------------|
| disks=/dev/sda  |           |         |              |
| disks=/dev/sda1 |           |         |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [sampler_atasmart](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_sampler_atasmart.man)
* **This sampler is retired and used for experimental purposes.**

| Options         | Assertion | Results | Description  |
|-----------------|-----------|---------|--------------|
| disks=/dev/sda  |           |         |              |
| disks=/dev/sda1 |           |         |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [shm](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_shm_sampler.man)
* **This sampler is retired and used for experimental purposes.**

| Options                                                               | Assertion | Results | Description |
|-----------------------------------------------------------------------|-----------|---------|-------------|
| shm_index=\<name\>                                                    |           |         |             |
| shm_boxmax=\<int\>                                                    |           |         |             |
| shm_array_max=\<int\>                                                 |           |         |             |
| shm_metric_max=\<int\>                                                |           |         |             |
| shm_set_timeout=\<int\>                                               |           |         |             |
| shm_index; shm_boxmax                                                 |           |         |             |
| shm_index; shm_array_max                                              |           |         |             |
| shm_index; shm_metric_max                                             |           |         |             |
| shm_index; shm_set_timeout                                            |           |         |             |
| shm_bowmax; shm_array_max                                             |           |         |             |
| shm_bowmax; shm_metric_max                                            |           |         |             |
| shm_bowmax; shm_set_timeout                                           |           |         |             |
| shm_array_max; shm_metric_max                                         |           |         |             |
| shm_array_max; shm_set_timeout                                        |           |         |             |
| shm_metric_max; shm_set_timeout                                       |           |         |             |
| shm_index; shm_boxmax; shm_array_max                                  |           |         |             |
| shm_index; shm_boxmax; shm_metric_max                                 |           |         |             |
| shm_index; shm_boxmax; shm_set_timeout                                |           |         |             |
| shm_bowmax; shm_array_max; shm_metric_max                             |           |         |             |
| shm_bowmax; shm_array_max; shm_set_timeout                            |           |         |             |
| shm_array_max; shm_metric_max; shm_set_timeout                        |           |         |             |
| shm_index; shm_boxmax; shm_array_max; shm_metric_max                  |           |         |             |
| shm_index; shm_boxmax; shm_array_max; shm_set_timeout                 |           |         |             |
| shm_bowmax; shm_array_max; shm_metric_max; shm_set_timeout            |           |         |             |
| shm_index; shm_boxmax; shm_array_max; shm_metric_max; shm_set_timeout |           |         |             |
* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [slurm_sampler](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_slurm_sampler.man)
| Options                       | STREAM=NAME | MAX_JOBS=1:5:20 | MAX_TASKS=1:10:30 | Assertion(s) | Description  |
|-------------------------------|-------------|-----------------|-------------------|--------------|--------------|
| stream= STREAM                |             |                 |                   |              |              |
| job_count= MAX_JOBS           |             |                 |                   |              |              |
| task_count= MAX_TASKS         |             |                 |                   |              |              |
| stream; job_count             |             |                 |                   |              |              |
| stream; task_count            |             |                 |                   |              |              |
| job_count; task_count         |             |                 |                   |              |              |
| stream; job_count; task_count |             |                 |                   |              |              |
| Default (no option is set)    |             |                 |                   |              |              |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [switchx](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/switchx.c)
* **This sampler is retired and used for experimental purposes.**

| Configurations                 | Assertion | Results | Description |
|--------------------------------|-----------|---------|-------------|
| set=\<setname\>                |           |         |             |
| set=\" "                       |           |         |             |
| **don't initialize ```set```** |           |         |             |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 


## [switchx_eth](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/switchx_eth.c)
* **This sampler is retired and used for experimental purposes.**

| Configurations                 | Assertion | Results | Description |
|--------------------------------|-----------|---------|-------------|
| set=\<setname\>                |           |         |             |
| set=\" "                       |           |         |             |
| **don't initialize ```set```** |           |         |             |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [sysclassib](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_sysclassib.man)
| Options                               | Assertion | Results | Description |
|---------------------------------------|-----------|---------|-------------|
| metrics_type=0                        |           |         |             |
| ports= CARD1.PORT1                    |           |         |             |
| ports= CARD2.PORT2                    |           |         |             |
| metrics_type=0; ports= CARD1.PORT1    |           |         |             |
| metrics_type=0; ports= CARD2.PORT2    |           |         |             |
| metrics_type=1; ports= CARD1.PORT1    |           |         |             |
| metrics_type=1; ports= CARD2.PORT2    |           |         |             |
| metrics_type(default); ports(default) |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [syspapi](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_syspapi_sampler.man)
| Options                                           | cfg_file=PATH | events=PAPI_TOT_INS | events=PAPI_TOT_CYC | Assertion(s) | Description  |
|---------------------------------------------------|---------------|---------------------|---------------------|--------------|--------------|
| cumulative=0; auto_pause=0                        |               |                     |                     |              |              |
| cumulative=0; auto_pause=1                        |               |                     |                     |              |              |
| cumulative=1; auto_pause=0                        |               |                     |                     |              |              |
| cumulative=1; auto_pause=1                        |               |                     |                     |              |              |
| cumulative=0; auto_pause=0; cfg_file=PATH; events | n/a           |                     |                     |              |              |
| cumulative=0; auto_pause=1; cfg_file=PATH; events | n/a           |                     |                     |              |              |
| cumulative=1; auto_pause=0; cfg_file=PATH; events | n/a           |                     |                     |              |              |
| cumulative=1; auto_pause=1; cfg_file=PATH; events | n/a           |                     |                     |              |              |
* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [tx2mon](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/tx2mon/Plugin_tx2mon.man)
| Options                   | array=1 | auto-schema=1 | extra=1 | array=0 | auto=schema=0 | extra=0 | Assertion(s) | Description |
|---------------------------|---------|---------------|---------|---------|---------------|---------|--------------|-------------|
| array                     |         | n/a           | n/a     |         | n/a           | n/a     |              |             |
| auto-schema               | n/a     |               | n/a     | n/a     |               | n/a     |              |             |
| extra                     | n/a     | n/a           |         | n/a     | n/a           |         |              |             |
| array; auto-schema        |         |               | n/a     |         |               | n/a     |              |             |
| array; extra              |         | n/a           |         |         | n/a           |         |              |             |
| auto-schema; extra        | n/a     |               |         | n/a     |               |         |              |             |
| array; auto-schema; extra |         |               |         |         |               |         |              |             |
| default                   |         |               |         |         |               |         |              |             |
* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [variable](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/variable/Plugin_variable.man)
| Options                                 | Assertion | Results | Description |
|-----------------------------------------|-----------|---------|-------------|
| instance=vm1_1/variable                 |           |         |             |
| schema=string1                          |           |         |             |
| instance=vm1_1/variable; schema=string1 |           |         |             |
* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [vmstat](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/sampler/vmstat/Plugin_vmstat.man)
* There are no options specific to this sampler plugin. This plugin uses the sampler_base base class. Please see the table for [ldms_sampler_base](#ldms_sampler_base) and ldms_sampler_base.man for information about the base class configuration attributes.


## [ldms_sampler_base](https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldms_sampler_base.man)
<details>
  <summary>ldms_sampler_base</summary>

Use the following two tables (**Sampler** and **ldms_sampler_base** Options) to generate the list of sampler test cases of the ldms_sampler_base option combinations.
| Sampler             | Test Case        | Results | Description |
|---------------------|------------------|---------|-------------|
| app_sampler         |                  |         |             |
| appinfo             |                  |         |             |
| aries_mmr           |                  |         |             |
| array_example       |                  |         |             |
| clock               |                  |         |             |
| cray_power_sampler  |                  |         |             |
| cray_system_sampler |                  |         |             |
| dstat               |                  |         |             |
| filesingle          |                  |         |             |
| generic_sampler     |                  |         |             |
| grp_test            |                  |         |             |
| hello_sampler       |                  |         |             |
| ibm_occ             |                  |         |             |
| ibnet               |                  |         |             |
| job_info            |                  |         |             |
| kgnilnd             |                  |         |             |
| jobid               |                  |         |             |
| edac                |                  |         |             |
| lnet_stats          |                  |         |             |
| loadavg             |                  |         |             |
| lustre2_client      |                  |         |             |
| llnl-lustre-*       |                  |         |             |
| meminfo             |                  |         |             |
| msr_interlagos      |                  |         |             |
| opa2                |                  |         |             |
| papi_sampler        |                  |         |             |
| perfevent           |                  |         |             |
| procdiskstats       |                  |         |             |
| procinterrupts      |                  |         |             |
| procnetdev          |                  |         |             |
| procnfs             |                  |         |             |
| procstat            |                  |         |             |
| sampler_atasmart    |                  |         |             |
| shm                 |                  |         |             |
| slurm_sampler       |                  |         |             |
| switchx             |                  |         |             |
| switchx_eth         |                  |         |             |
| synthetic           |                  |         |             |
| sysclassib          |                  |         |             |
| syspapi             |                  |         |             |
| test_sampler        |                  |         |             |
| tx2mon              |                  |         |             |
| variable            |                  |         |             |
| vmstat              |                  |         |             |
| **sampler**         | job_end=\<name\> |         |             |


Use the following table as a guide to create the correct test cases and identify any test failures. 

| ldms_sampler_base Options                                         | Assertion | Results | Description |
|-------------------------------------------------------------------|-----------|---------|-------------|
| schema=\<schema\>                                                 |           |         |             |
| component_id=\<compid\>                                           |           |         |             |
| job_set=\<name\>                                                  |           |         |             |
| job_id=\<name\>                                                   |           |         |             |
| app_id=\<name\>                                                   |           |         |             |
| job_start=\<name\>                                                |           |         |             |
| job_end=\<name\>                                                  |           |         |             |
| schema; component_id                                              |           |         |             |
| schema; job_set                                                   |           |         |             |
| schema; job_id                                                    |           |         |             |
| schema; app_id                                                    |           |         |             |
| schema; job_start                                                 |           |         |             |
| schema; job_end                                                   |           |         |             |
| component_id; job_set                                             |           |         |             |
| component_id; job_id                                              |           |         |             |
| component_id; app_id                                              |           |         |             |
| component_id; job_start                                           |           |         |             |
| component_id; job_end                                             |           |         |             |
| job_set; job_id                                                   |           |         |             |
| job_set; app_id                                                   |           |         |             |
| job_set; job_start                                                |           |         |             |
| job_set; job_end                                                  |           |         |             |
| job_id; app_id                                                    |           |         |             |
| job_id; job_start                                                 |           |         |             |
| job_id; job_end                                                   |           |         |             |
| app_id; job_start                                                 |           |         |             |
| app_id; job_end                                                   |           |         |             |
| job_start; job_end                                                |           |         |             |
| schema; component_id; job_set                                     |           |         |             |
| schema; component_id; job_id                                      |           |         |             |
| schema; component_id; app_id                                      |           |         |             |
| schema; component_id; job_start                                   |           |         |             |
| schema; component_id; job_end                                     |           |         |             |
| component_id; job_set; job_id                                     |           |         |             |
| component_id; job_set; app_id                                     |           |         |             |
| component_id; job_set; job_start                                  |           |         |             |
| component_id; job_set; job_end                                    |           |         |             |
| job_set; job_id; app_id                                           |           |         |             |
| job_set; job_id; job_start                                        |           |         |             |
| job_set; job_id; job_end                                          |           |         |             |
| job_id; app_id; job_start                                         |           |         |             |
| job_id; app_id; job_end                                           |           |         |             |
| app_id; job_start; job_end                                        |           |         |             |
| schema; component_id; job_set; job_id                             |           |         |             |
| schema; component_id; job_set; app_id                             |           |         |             |
| schema; component_id; job_set; job_start                          |           |         |             |
| schema; component_id; job_set; job_end                            |           |         |             |
| component_id; job_set; job_id; app_id                             |           |         |             |
| component_id; job_set; job_id; job_start                          |           |         |             |
| component_id; job_set; job_id; job_end                            |           |         |             |
| job_set; job_id; app_id; job_start                                |           |         |             |
| job_set; job_id; app_id; job_end                                  |           |         |             |
| job_id; app_id; job_start; job_end                                |           |         |             |
| schema; component_id; job_set; job_id; app_id                     |           |         |             |
| schema; component_id; job_set; job_id; job_start                  |           |         |             |
| schema; component_id; job_set; job_id; job_end                    |           |         |             |
| component_id; job_set; job_id; app_id; job_start                  |           |         |             |
| component_id; job_set; job_id; app_id; job_end                    |           |         |             |
| job_set; job_id; app_id; job_start; job_end                       |           |         |             |
| schema; component_id; job_set; job_id; app_id; job_start          |           |         |             |
| schema; component_id; job_set; job_id; app_id; job_end            |           |         |             |
| component_id; job_set; job_id; app_id; job_start; job_end         |           |         |             |
| schema; component_id; job_set; job_id; app_id; job_start; job_end |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

</details>

# Stores 
* **Tested By**: make installcheck

## [store_csv](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_csv.man)
| Options                     | Combinations of 1 | Combinations of 2 | Combinations of 3 | Combinations of 4 | Combinations of 5 | Combinations of 6 | Combinations of 7 | Combinations of 8 | Combinations of 9 | Combinations of 10 | Combinations of 11 | Assertion(s) |
|-----------------------------|-------------------|-------------------|-------------------|-------------------|-------------------|-------------------|-------------------|-------------------|-------------------|--------------------|--------------------|--------------|
| altheader=0                 |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| altheader=!0                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| typeheader=0                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| typeheader=1                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| typeheader=2                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| ietfcsv=0                   |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| ietfscv=1                   |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| buffer=0                    |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| buffer=1                    |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| buffer=N                    |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| buffertype=2                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| buffertype=4                |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rolltype=1                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rolltype=2                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rolltype=3                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rolltype=4                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rolltype=5                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rollover=0                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rollover=2                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| userdata=0                  |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| userdata=!0                 |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| create_perm=0               |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| create_perm=0600            |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| create_uid=\<numeric-uid>   |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| create_gid=\<numeric-gid>   |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| rename_template=\<metapath> |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              |
| Default (no values set)     |                   |                   |                   |                   |                   |                   |                   |                   |                   |                    |                    |              

* _Where each option (and their corresponding value) are combined with all other options for the various lengths in Columns 1-11._ 
  * _**Example: Combinations of 6 with altheader=0:**_
      1. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=2, rolltype=1 
      2. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=2, rolltype=2
      3. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=2, rolltype=3
      4. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=2, rolltype=4
      5. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=2, rolltype=5
      6. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=4, rolltype=1 
      7. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=4, rolltype=2
      8. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=4, rolltype=3
      9. altheader=0, typeheader=0, ietfcsv=0, buffer=0, buffertype=4, rolltype=4
      10. etc......
* _Where each assertion is a specific combination of options (i.e. Example 4. would be assertion number "x")

| Options for rename_template         | Assertion | Results | Description |
|-------------------------------------|-----------|---------|-------------|
| rename_uid; rename_gid              |           |         |             |
| rename_perm                         |           |         |             |
| rename_uid; rename_gid; rename_perm |           |         |             |
|                                     |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_flatfile](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/store/store_flatfile/Plugin_store_flatfile.man)
| Options                             | Assertion | Results | Description |
|-------------------------------------|-----------|---------|-------------|
| schema=meminfo                      |           |         |             |
| schema=vmstat                       |           |         |             |
| schema=dstat                        |           |         |             |
| schema=meminfo; metric=Active       |           |         |             |
| schema=vmstat; metric=nr_free_pages |           |         |             |
| **schema=vmstat; metric=Active**    |           |         |             |
| schema=dstat; metric=read_bytes     |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_function_csv](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_function_csv.man)
| Options            | Combinations of 1 | Combinations of 2 | Combinations of 3 | Combinations of 4 | Combinations of 5 | Assertions |
|--------------------|-------------------|-------------------|-------------------|-------------------|-------------------|------------|
| altheader=0        |                   |                   |                   |                   |                   |            |
| altheader=!0       |                   |                   |                   |                   |                   |            |
| ageusec=\<ageusec> |                   |                   |                   |                   |                   |            |
| buffer=0           |                   |                   |                   |                   |                   |            |
| buffer=1           |                   |                   |                   |                   |                   |            |
| buffer=N           |                   |                   |                   |                   |                   |            |
| buffertype=3       |                   |                   |                   |                   |                   |            |
| buffertype=4       |                   |                   |                   |                   |                   |            |
| rolltype=1         |                   |                   |                   |                   |                   |            |
| rolltype=2         |                   |                   |                   |                   |                   |            |
| rolltype=3         |                   |                   |                   |                   |                   |            |
| rolltype=4         |                   |                   |                   |                   |                   |            |

* _Where each option (and their corresponding value) are combined with all other options for the various lengths in Columns 1-5._ 
  * _**Example: Combinations of 4 with altheader=0:**_
       1. altheader=0, ageusec=\<ageusec>, buffer=0, buffertype=3
       2. altheader=0, ageusec=\<ageusec>, buffer=0, buffertype=4
       3. altheader=0, ageusec=\<ageusec>, buffer=0, rolltype=1
       4. altheader=0, ageusec=\<ageusec>, buffer=0, rolltype=2
       5. altheader=0, ageusec=\<ageusec>, buffer=0, rolltype=3
       6. altheader=0, ageusec=\<ageusec>, buffer=0, rolltype=4
       7. altheader=0, ageusec=\<ageusec>, buffer=1, buffertype=3
       8. altheader=0, ageusec=\<ageusec>, buffer=1, buffertype=4
       9. altheader=0, ageusec=\<ageusec>, buffer=1, rolltype=1
      10. etc....
  * _\<ageusec> can be the same or can be set to short, medium and long times. Keep in mind that if it is set to various times, these times must also be tested and combined with all other options for each combination length._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_sos](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_csv.man)
| Options                             | Assertion | Results | Description |
|-------------------------------------|-----------|---------|-------------|
| schema=meminfo                      |           |         |             |
| schema=vmstat                       |           |         |             |
| schema=dstat                        |           |         |             |
| schema=meminfo; metric=Active       |           |         |             |
| schema=vmstat; metric=nr_free_pages |           |         |             |
| **schema=vmstat; metric=Active**    |           |         |             |
| schema=dstat; metric=read_bytes     |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_rabbitkw](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_rabbitkw.man)

| Options                                                                                                               | Assertion | Results | Description |
|-----------------------------------------------------------------------------------------------------------------------|-----------|---------|-------------|
| port=\<port number>                                                                                                   |           |         |             |
| exchange=\<exch>                                                                                                      |           |         |             |
| vhost=\<vhost>                                                                                                        |           |         |             |
| user=\<user>                                                                                                          |           |         |             |
| pwfile=\<auth>                                                                                                        |           |         |             |
| extraprops=\<y/n>                                                                                                     |           |         |             |
| retry=\<sec>                                                                                                          |           |         |             |
| port=\<port number>; exchange=\<exch>                                                                                 |           |         |             |
| port=\<port number>; vhost=\<vhost>                                                                                   |           |         |             |
| port=\<port number>; user=\<user>                                                                                     |           |         |             |
| port=\<port number>; pwfile=\<auth>                                                                                   |           |         |             |
| port=\<port number>; extraprops=\<y/n>                                                                                |           |         |             |
| port=\<port number>; retry=\<sec>                                                                                     |           |         |             |
| exchange=\<exch>; vhost=\<vhost>                                                                                      |           |         |             |
| exchange=\<exch>; user=\<user>                                                                                        |           |         |             |
| exchange=\<exch>; pwfile=\<auth>                                                                                      |           |         |             |
| exchange=\<exch>; extraprops=\<y/n>                                                                                   |           |         |             |
| exchange=\<exch>; retry=\<sec>                                                                                        |           |         |             |
| vhost=\<vhost>; user=\<user>                                                                                          |           |         |             |
| vhost=\<vhost>; pwfile=\<auth>                                                                                        |           |         |             |
| vhost=\<vhost>; extraprops=\<y/n>                                                                                     |           |         |             |
| vhost=\<vhost>; retry=\<sec>                                                                                          |           |         |             |
| user=\<user>; pwfile=\<auth>                                                                                          |           |         |             |
| user=\<user>; extraprops=\<y/n>                                                                                       |           |         |             |
| user=\<user>; retry=\<sec>                                                                                            |           |         |             |
| pwfile=\<auth>; extraprops=\<y/n>                                                                                     |           |         |             |
| pwfile=\<auth>; retry=\<sec>                                                                                          |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>                                                                 |           |         |             |
| port=\<port number>; exchange=\<exch>; user=\<user>                                                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; pwfile=\<auth>                                                                 |           |         |             |
| port=\<port number>; exchange=\<exch>; retry=\<sec>                                                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; extraprops=\<y/n>                                                              |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>                                                                        |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; pwfile=\<auth>                                                                      |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; extraprops=\<y/n>                                                                   |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; retry=\<sec>                                                                        |           |         |             |
| vhost=\<vhost>; user=\<user>; pwfile=\<auth>                                                                          |           |         |             |
| vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                                                                       |           |         |             |
| vhost=\<vhost>; user=\<user>; retry=\<sec>                                                                            |           |         |             |
| user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                                                                       |           |         |             |
| user=\<user>; pwfile=\<auth>; retry=\<sec>                                                                            |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; user=\<user>                                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; pwfile=\<auth>                                                 |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; extraprops=\<y/n>                                              |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; retry=\<sec>                                                   |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>                                                        |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                                                     |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; retry=\<sec>                                                          |           |         |             |
| vhost=\<vhost>; user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                                                       |           |         |             |
| vhost=\<vhost>; user=\<user>; pwfile=\<auth>; retry=\<sec>                                                            |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>                                  |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                                |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; user=\<user>; retry=\<sec>                                     |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                                     |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>; retry=\<sec>                                          |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>; extraprops=\<y/n>               |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>; retry=\<sec>                    |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>; extraprops=\<y/n>; retry=\<sec>                       |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>; extraprops=\<y/n>; retry=\<sec> |           |         |             |
| Default (nothing set)                                                                                                 |           |         |             |
* _Where each option ending with \";" is set in the configuration file._

| Extra rabbitkw Options              | Assertion | Results | Description |
|-------------------------------------|-----------|---------|-------------|
| extraprops=y                        |           |         |             |
| logmsg=y                            |           |         |             |
| useserver=y                         |           |         |             |
| extraprops=y; logmsg=y              |           |         |             |
| extraprops=y; useserver=y           |           |         |             |
| logmsg=y; useserver=y               |           |         |             |
| extraprops=y; logmsg=y; useserver=y |           |         |             |
| extraprops=n                        |           |         |             |
| logmsg=n                            |           |         |             |
| useserver=n                         |           |         |             |
| extraprops=n; logmsg=n              |           |         |             |
| extraprops=n; useserver=n           |           |         |             |
| logmsg=n; useserver=n               |           |         |             |
| extraprops=n; logmsg=n; useserver=n |           |         |             |
| Default (no options enabled)        |           |         |             |


| userserver=\<y/n> Options | Assertion | Results | Description |
|---------------------------|-----------|---------|-------------|
| heartbeat=\<sec>          |           |         |             |
| timeout = \<msec>         |           |         |             |
| retry=\<sec>              |           |         |             |
| heartbeat; timeout        |           |         |             |
| heartbeat; retry          |           |         |             |
| timeout; retry            |           |         |             |
| heartbeat; timeout; retry |           |         |             |

* **Total Assertions for store_rabbitkw:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_rabbitv3](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_rabbitv3.man)
| Options                                                                                                 | Assertion | Results | Description |
|---------------------------------------------------------------------------------------------------------|-----------|---------|-------------|
| port=\<port number>                                                                                     |           |         |             |
| exchange=\<exch>                                                                                        |           |         |             |
| vhost=\<vhost>                                                                                          |           |         |             |
| user=\<user>                                                                                            |           |         |             |
| pwfile=\<auth>                                                                                          |           |         |             |
| extraprops=\<y/n>                                                                                       |           |         |             |
| port=\<port number>; exchange=\<exch>                                                                   |           |         |             |
| port=\<port number>; vhost=\<vhost>                                                                     |           |         |             |
| port=\<port number>; user=\<user>                                                                       |           |         |             |
| port=\<port number>; pwfile=\<auth>                                                                     |           |         |             |
| port=\<port number>; extraprops=\<y/n>                                                                  |           |         |             |
| exchange=\<exch>; vhost=\<vhost>                                                                        |           |         |             |
| exchange=\<exch>; user=\<user>                                                                          |           |         |             |
| exchange=\<exch>; pwfile=\<auth>                                                                        |           |         |             |
| exchange=\<exch>; extraprops=\<y/n>                                                                     |           |         |             |
| vhost=\<vhost>; user=\<user>                                                                            |           |         |             |
| vhost=\<vhost>; pwfile=\<auth>                                                                          |           |         |             |
| vhost=\<vhost>; extraprops=\<y/n>                                                                       |           |         |             |
| user=\<user>; pwfile=\<auth>                                                                            |           |         |             |
| user=\<user>; extraprops=\<y/n>                                                                         |           |         |             |
| pwfile=\<auth>; extraprops=\<y/n>                                                                       |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>                                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; user=\<user>                                                     |           |         |             |
| port=\<port number>; exchange=\<exch>; pwfile=\<auth>                                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; extraprops=\<y/n>                                                |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>                                                          |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; pwfile=\<auth>                                                        |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; extraprops=\<y/n>                                                     |           |         |             |
| vhost=\<vhost>; user=\<user>; pwfile=\<auth>                                                            |           |         |             |
| vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                                                         |           |         |             |
| user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                                                         |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; user=\<user>                                     |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; pwfile=\<auth>                                   |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; extraprops=\<y/n>                                |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>                                          |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                                       |           |         |             |
| vhost=\<vhost>; user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                                         |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>                    |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>; user=\<user>; extraprops=\<y/n>                  |           |         |             |
| exchange=\<exch>; vhost=\<vhost>; user=\<user>; pwfile=\<auth>; extraprops=\<y/n>                       |           |         |             |
| port=\<port number>; exchange=\<exch>; vhost=\<vhost>;  user=\<user>; pwfile=\<auth>; extraprops=\<y/n> |           |         |             |
| Default (nothing set)                                                                                   |           |         |             |
* _Where each option ending with \";" is set in the configuration file._

* **Total Assertions for store_rabbitv3:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [store_app](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_app.man)
| Options                | Assertion | Results | Description |
|------------------------|-----------|---------|-------------|
| perm=0600              |           |         |             |
| Default - perm not set |           |         |             |


## [store_slurm](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_man.man)
| Options                     | Assertion | Results | Description |
|-----------------------------|-----------|---------|-------------|
| verbosity=0                 |           |         |             |
| verbosity=1                 |           |         |             |
| verbosity=2                 |           |         |             |
| Default (verbosity not set) |           |         |             |

## [store_papi](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/Plugin_store_papi.man)
| Options                | Assertion | Results | Description |
|------------------------|-----------|---------|-------------|
|  path= STORE_ROOT_PATH |           |         |             |

## [kokkos_store](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/store/kokkos/kokkos_store.c)
* TODO
## [hello_stream_store](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/src/store/hello_stream/Plugin_hello_stream_store.man)
| Options                  | Assertion | Results | Description |
|--------------------------|-----------|---------|-------------|
| buffer=0                 |           |         |             |
| buffer=1                 |           |         |             |
| Default (buffer not set) |           |         |             |

# Authentications
* **Tested By**: ldms-test, make installcheck
* Usage: 
Include ```-a <AUTH_PLUGIN> [options]``` at the end of the ldmsd command.
## [munge](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldms_auth_munge.man)
| Options                          | Assertion | Results | Description  |
|----------------------------------|-----------|---------|--------------|
| -A socket=\<PATH\>               |           |         |              |
| Default PATH (-A socket not set) |           |         |              |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [naive](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldms_auth_naive.man)
| Options                        | Assertion | Results | Description |
|--------------------------------|-----------|---------|-------------|
| -A uid=\<UID\>                 |           |         |             |
| -A gid=\<GID\>                 |           |         |             |
| -A uid=\<UID\>; -A gid=\<GID\> |           |         |             |
| Default (no options are set)   |           |         |             |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [none](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldms_auth_none.man)
| Options                       | Assertion | Results | Description |
|-------------------------------|-----------|---------|-------------|
| -a none                       |           |         |             |
| Default (auth_non is not set) |           |         |             |

* _NOTE: running "ldmsd -x sock:1024 -a none" is equivalent to simply running "ldmsd -x sock:1024"_
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [ovis](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldms_auth_ovis.man)
| Options                                               | secretword=ovisauthone | secretword=ldmstest | secretword=ldms (this should be Xfail) | Assertion(s) | Description  |
|-------------------------------------------------------|------------------------|---------------------|----------------------------------------|--------------|--------------|
| -A conf=\<PATH\>                                      |                        |                     |                                        |              |              |
| export LDMS_AUTH_FILE=\<PATH\>                        |                        |                     |                                        |              |              |
| $HOME/.ldmsauth.conf (e.g. /etc/password/..)          |                        |                     |                                        |              |              |
| $SYSCONFIGDIR/ldmsauth.conf (e.g. /etc/ldmsauth.conf) |                        |                     |                                        |              |              |

# Additional LDMSD Configurations

## [failover](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldmsd_failover.man)
| Options                                          | USEC=1500000; FLOAT=3; auto_switch=0 | USEC=2000000; FLOAT=1; auto_switch=0 | USEC=2500000; FLOAT=2.5; auto_switch=0 | USEC=1500000; FLOAT=3; auto_switch=0 | USEC=2000000; FLOAT=1; auto_switch=0 | USEC=2500000; FLOAT=2.5; auto_switch=0 | Assertion(s) |
|--------------------------------------------------|--------------------------------------|--------------------------------------|----------------------------------------|--------------------------------------|--------------------------------------|----------------------------------------|--------------|
| peer_name=\<NAME>                                |                                      |                                      |                                        |                                      |                                      |                                        |              |
| interval=\<USEC>                                 |                                      |                                      |                                        |                                      |                                      |                                        |              |
| timout_factor=\<FLOAT>                           |                                      |                                      |                                        |                                      |                                      |                                        |              |
| auto_switch=\<0/1>                               |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; interval                              |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; timeout_factor                        |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; auto_switch                           |                                      |                                      |                                        |                                      |                                      |                                        |              |
| interval; timeout_factor                         |                                      |                                      |                                        |                                      |                                      |                                        |              |
| interval; auto_switch                            |                                      |                                      |                                        |                                      |                                      |                                        |              |
| timout_factor; auto_switch                       |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; interval; timeout_factor              |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; interval; auto_switch                 |                                      |                                      |                                        |                                      |                                      |                                        |              |
| interval; timeout_factor; auto_switch            |                                      |                                      |                                        |                                      |                                      |                                        |              |
| peer_name; interval; timeout_factor; auto_switch |                                      |                                      |                                        |                                      |                                      |                                        |              |
| Default (nothing is set)                         |                                      |                                      |                                        |                                      |                                      |                                        |              |

* _Where each option ending with \";" is set in the configuration file._
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [setgroup](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldmsd_setgroup.man)
* This configuration is tested with the plugin sampler - [grp_test](#grp_test) from above. Please refer to this for the configuration option combinations.
## [ldmsctl](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldmsd_setgroup.man)
<details><summary>ldmsctl Options</summary>

| ldmsctl Command Options                                            | Assertion   | Pass/Fail/Incomplete | Description |
|-----------------------------------------------------------------------|-------------|----------------------|-------------|
| --xprt _"XPRT"_                                                       |             |                      |             |
| -a _"AUTH"_ \| --auth _" AUTH"_                                       |             |                      |             |
| --source _"SOURCE"_                                                   |             |                      |             |
| --script _"SCRIPT"_                                                   |             |                      |             |
| -h \| --help                                                          |             |                      |             |
| --xport sock; -a (--auth) ovis;                                       |             |                      |             |
| --xport sock; -a (--auth) ovis; --source \<PATH>                      |             |                      |             |
| --xport sock; -a (--auth) ovis; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport sock; -a (--auth) naive;                                      |             |                      |             |
| --xport sock; -a (--auth) naive; --source \<PATH>                     |             |                      |             |
| --xport sock; -a (--auth) naive; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport sock; -a (--auth) munge;                                      |             |                      |             |
| --xport sock; -a (--auth) munge;--source \<PATH>                      |             |                      |             |
| --xport sock; -a (--auth) munge; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport sock; -a (--auth) none;                                       |             |                      |             |
| --xport sock; -a (--auth) none;--source \<PATH>                       |             |                      |             |
| --xport sock; -a (--auth) none; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport rdma; -a (--auth) ovis;                                       |             |                      |             |
| --xport rdma; -a (--auth) ovis; --source \<PATH>                      |             |                      |             |
| --xport rdma; -a (--auth) ovis; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport rdma; -a (--auth) naive;                                      |             |                      |             |
| --xport rdma; -a (--auth) naive; --source \<PATH>                     |             |                      |             |
| --xport rdma; -a (--auth) naive; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport rdma; -a (--auth) munge;                                      |             |                      |             |
| --xport rdma; -a (--auth) munge;--source \<PATH>                      |             |                      |             |
| --xport rdma; -a (--auth) munge; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport rdma; -a (--auth) none;                                       |             |                      |             |
| --xport rdma; -a (--auth) none;--source \<PATH>                       |             |                      |             |
| --xport rdma; -a (--auth) none; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 
</details>

## [ldmsd_controller](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/ldmsd_controller.man)
<details><summary>Controller Options</summary>

| ldmsd_controller Command Options                                            | Assertion   | Pass/Fail/Incomplete | Description |
|-----------------------------------------------------------------------|-------------|----------------------|-------------|
| --xprt _"XPRT"_                                                       |             |                      |             |
| -a _"AUTH"_ \| --auth _" AUTH"_                                       |             |                      |             |
| --source _"SOURCE"_                                                   |             |                      |             |
| --script _"SCRIPT"_                                                   |             |                      |             |
| -h \| --help                                                          |             |                      |             |
| --xport sock; -a (--auth) ovis;                                       |             |                      |             |
| --xport sock; -a (--auth) ovis; --source \<PATH>                      |             |                      |             |
| --xport sock; -a (--auth) ovis; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport sock; -a (--auth) naive;                                      |             |                      |             |
| --xport sock; -a (--auth) naive; --source \<PATH>                     |             |                      |             |
| --xport sock; -a (--auth) naive; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport sock; -a (--auth) munge;                                      |             |                      |             |
| --xport sock; -a (--auth) munge;--source \<PATH>                      |             |                      |             |
| --xport sock; -a (--auth) munge; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport sock; -a (--auth) none;                                       |             |                      |             |
| --xport sock; -a (--auth) none;--source \<PATH>                       |             |                      |             |
| --xport sock; -a (--auth) none; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport rdma; -a (--auth) ovis;                                       |             |                      |             |
| --xport rdma; -a (--auth) ovis; --source \<PATH>                      |             |                      |             |
| --xport rdma; -a (--auth) ovis; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
| --xport rdma; -a (--auth) naive;                                      |             |                      |             |
| --xport rdma; -a (--auth) naive; --source \<PATH>                     |             |                      |             |
| --xport rdma; -a (--auth) naive; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport rdma; -a (--auth) munge;                                      |             |                      |             |
| --xport rdma; -a (--auth) munge;--source \<PATH>                      |             |                      |             |
| --xport rdma; -a (--auth) munge; --source \<PATH>; --script \<SCRIPT> |             |                      |             |
| --xport rdma; -a (--auth) none;                                       |             |                      |             |
| --xport rdma; -a (--auth) none;--source \<PATH>                       |             |                      |             |
| --xport rdma; -a (--auth) none; --source \<PATH>; --script \<SCRIPT>  |             |                      |             |
* **Total Assertions of ldmsctl:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 
</details>

## ctl & controller Options
* Below are a list of the ldms ctl & controller plugin options that have their own set of options and combinations to be tested. 

### config
| config Options                                | ldmsctl   |         |             | ldmsd_controller |         |             |
|-----------------------------------------------|-----------|---------|-------------|------------------|---------|-------------|
|                                               | Assertion | Results | Description | Assertion        | Results | Description |
| component_id _"component_id"_                 |           |         |             |                  |         |             |
| schema _"schema"_                             |           |         |             |                  |         |             |
| job_set _"job_set"_                           |           |         |             |                  |         |             |
| uid _"uid"_                                   |           |         |             |                  |         |             |
| gid _"gid"_                                   |           |         |             |                  |         |             |
| perm _"perm"_                                 |           |         |             |                  |         |             |
| component_id; schema                          |           |         |             |                  |         |             |
| component_id; job_set                         |           |         |             |                  |         |             |
| component_id; uid                             |           |         |             |                  |         |             |
| component_id; gid                             |           |         |             |                  |         |             |
| component_id; perm                            |           |         |             |                  |         |             |
| schema; job_set                               |           |         |             |                  |         |             |
| schema; uid                                   |           |         |             |                  |         |             |
| schema; gid                                   |           |         |             |                  |         |             |
| schema; perm                                  |           |         |             |                  |         |             |
| job_set; uid                                  |           |         |             |                  |         |             |
| job_set; gid                                  |           |         |             |                  |         |             |
| job_set; perm                                 |           |         |             |                  |         |             |
| uid; gid                                      |           |         |             |                  |         |             |
| uid; perm                                     |           |         |             |                  |         |             |
| gid; perm                                     |           |         |             |                  |         |             |
| component_id; schema; job_set                 |           |         |             |                  |         |             |
| component_id; schema; uid                     |           |         |             |                  |         |             |
| component_id; job_set; gid                    |           |         |             |                  |         |             |
| component_id; job_set; perm                   |           |         |             |                  |         |             |
| schema; job_set; uid                          |           |         |             |                  |         |             |
| schema; job_set; gid                          |           |         |             |                  |         |             |
| schema; job_set; perm                         |           |         |             |                  |         |             |
| job_set; uid; gid                             |           |         |             |                  |         |             |
| job_set; uid; perm                            |           |         |             |                  |         |             |
| uid; gid; perm                                |           |         |             |                  |         |             |
| component_id; schema; job_set; uid            |           |         |             |                  |         |             |
| component_id; schema; job_set; gid            |           |         |             |                  |         |             |
| component_id; schema; job_set; perm           |           |         |             |                  |         |             |
| schema; job_set; uid; gid                     |           |         |             |                  |         |             |
| schema; job_set; uid; perm                    |           |         |             |                  |         |             |
| job_set; uid; gid; perm                       |           |         |             |                  |         |             |
| component_id; schema; job_set; uid; gid       |           |         |             |                  |         |             |
| component_id; schema; job_set; uid; perm      |           |         |             |                  |         |             |
| schema; job_set; uid; gid; perm               |           |         |             |                  |         |             |
| component_id; schema; job_set; uid; gid; perm |           |         |             |                  |         |             |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### start 
| start Options                                | ldmsctl   |         |             | ldmsd_controller |         |            |
|----------------------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                                              | Assertion | Results | Description | Assertion        | Results | Descripton |
| offset _" offset"_ (set to <1/2 of interval) |           |         |             |                  |         |            |
| offset _" offset"_ (set to 0)                |           |         |             |                  |         |            |
| Default (no offset)                          |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### auth_add
| auth_add Options | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------|-----------|---------|-------------|------------------|---------|------------|
|                  | Assertion | Results | Description | Assertion        | Results | Descripton |
| plugin = none    |           |         |             |                  |         |            |
| plugin = ovis    |           |         |             |                  |         |            |
| plugin = munge   |           |         |             |                  |         |            |
| plugin = ugni    |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### listen
| listen Options                  | ldmsctl   |         |             | ldmsd_controller |         |            |
|---------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                                 | Assertion | Results | Description | Assertion        | Results | Descripton |
| host = _HOST_                   |           |         |             |                  |         |            |
| auth = _AUTH_REF                |           |         |             |                  |         |            |
| host = _HOST_; auth = _AUTH_REF |           |         |             |                  |         |            |
| Default (no options)            |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### prdcr_add
| prdcr_add Options                      | ldmsctl   |         |             | ldmsd_controller |         |            |
|----------------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                                        | Assertion | Results | Description | Assertion        | Results | Descripton |
| perm _"permission"_                    |           |         |             |                  |         |            |
| auth _"AUTH_REF"_                      |           |         |             |                  |         |            |
| perm _"permission"_; auth _"AUTH_REF"_ |           |         |             |                  |         |            |
| Default (no options)                   |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### prdcr_start
| prdcr_start Options          | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                              | Assertion | Results | Description | Assertion        | Results | Descripton |
| interval _"interval"_ (slow) |           |         |             |                  |         |            |
| interval _"interval"_ (med)  |           |         |             |                  |         |            |
| interval _"interval"_ (fast) |           |         |             |                  |         |            |
| Default (interval not set)   |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### prdcr_start_regex
| prdcr_start_regex Options    | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                              | Assertion | Results | Description | Assertion        | Results | Descripton |
| interval _"interval"_ (slow) |           |         |             |                  |         |            |
| interval _"interval"_ (med)  |           |         |             |                  |         |            |
| interval _"interval"_ (fast) |           |         |             |                  |         |            |
| Default (interval not set)   |           |         |             |                  |         |            |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### prdcr_status
| prdcr_status Options   | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------|-----------|---------|-------------|------------------|---------|------------|
|                        | Assertion | Results | Description | Assertion        | Results | Descripton |
| name _"name"_          |           |         |             |                  |         |            |
| Default (name not set) |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### updtr_add
| updtr_add Options                                                                  | ldmsctl   |         |             | ldmsd_controller |         |             |
|------------------------------------------------------------------------------------|-----------|---------|-------------|------------------|---------|-------------|
|                                                                                    | Assertion | Results | Description | Assertion        | Results | Description |
| offset _"offset"_                                                                  |           |         |             |                  |         |             |
| push _"onchange"_                                                                  |           |         |             |                  |         |             |
| push _"true"_                                                                      |           |         |             |                  |         |             |
| auto_interval _"true"_                                                             |           |         |             |                  |         |             |
| auto_interval _"false"_                                                            |           |         |             |                  |         |             |
| perm _"permission"_                                                                |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_                                               |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_                                                   |           |         |             |                  |         |             |
| offset _"offset"_; auto_interval _"true"_                                          |           |         |             |                  |         |             |
| offset _"offset"_; auto_interval _"false"_                                         |           |         |             |                  |         |             |
| offset _"offset"_; perm _"permission"_                                             |           |         |             |                  |         |             |
| push _"onchange"_; auto_interval _"true"_                                          |           |         |             |                  |         |             |
| push _"onchange"_; auto_interval _"false"_                                         |           |         |             |                  |         |             |
| push _"onchange"_; perm _"permission"_                                             |           |         |             |                  |         |             |
| push _"true"_; auto_interval _"true"_                                              |           |         |             |                  |         |             |
| push _"true"_; auto_interval _"false"_                                             |           |         |             |                  |         |             |
| push _"true"_;  perm _"permission"_                                                |           |         |             |                  |         |             |
| auto_interval _"true"_; perm _"permission"_                                        |           |         |             |                  |         |             |
| auto_interval _"false"_; perm _"permission"_                                       |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_; auto_interval _"true"_                       |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_; auto_interval _"false"_                      |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_; perm _"permission"_                          |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_; auto_interval _"true"_                           |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_; auto_interval _"false"_                          |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_; perm _"permission"_                              |           |         |             |                  |         |             |
| offset _"offset"_; auto_interval _"true"_; perm _"permission"_                     |           |         |             |                  |         |             |
| offset _"offset"_; auto_interval _"false"_; perm _"permission"_                    |           |         |             |                  |         |             |
| push _"onchange"_; auto_interval _"true"_ ; perm _"permission"_                    |           |         |             |                  |         |             |
| push _"onchange"_; auto_interval _"false"_ ; perm _"permission"_                   |           |         |             |                  |         |             |
| push _"true"_; auto_interval _"true"_ ; perm _"permission"_                        |           |         |             |                  |         |             |
| push _"true"_; auto_interval _"false"_ ; perm _"permission"_                       |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_; auto_interval _"true"_; perm _"permission"_  |           |         |             |                  |         |             |
| offset _"offset"_; push _"onchange"_; auto_interval _"false"_; perm _"permission"_ |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_; auto_interval _"true"_; perm _"permission"_      |           |         |             |                  |         |             |
| offset _"offset"_; push _"true"_; auto_interval _"false"_; perm _"permission"_     |           |         |             |                  |         |             |
| Default (name not set)                                                             |           |         |             |                  |         |             |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### updtr_match_add
| updtr_match_add Options | ldmsctl   |         |             | ldmsd_controller |         |            |
|-------------------------|-----------|---------|-------------|------------------|---------|------------|
|                         | Assertion | Results | Description | Assertion        | Results | Descripton |
| match=inst              |           |         |             |                  |         |            |
| match=inst              |           |         |             |                  |         |            |
| Default (match not set) |           |         |             |                  |         |            |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### updtr_match_del
| updtr_match_del Options | ldmsctl   |         |             | ldmsd_controller |         |            |
|-------------------------|-----------|---------|-------------|------------------|---------|------------|
|                         | Assertion | Results | Description | Assertion        | Results | Descripton |
| match=inst              |           |         |             |                  |         |            |
| match=inst              |           |         |             |                  |         |            |
| Default (match not set) |           |         |             |                  |         |            |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### updtr_start
| updtr_start Options                      | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------------------------|-----------|---------|-------------|------------------|---------|------------|
|                                          | Assertion | Results | Description | Assertion        | Results | Descripton |
| interval=_"interval"_                    |           |         |             |                  |         |            |
| offset=_"offset"_                        |           |         |             |                  |         |            |
| interval=_"interval"_; offset=_"offset"_ |           |         |             |                  |         |            |
| Default (not set)                        |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### strgp_add
| strgp_add Options    | ldmsctl   |         |             | ldmsd_controller |         |            |
|----------------------|-----------|---------|-------------|------------------|---------|------------|
|                      | Assertion | Results | Description | Assertion        | Results | Descripton |
| perm =_"permission"_ |           |         |             |                  |         |            |
| Default (not set)    |           |         |             |                  |         |            |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### strgp_stop
| strgp_stop Options     | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------|-----------|---------|-------------|------------------|---------|------------|
|                        | Assertion | Results | Description | Assertion        | Results | Descripton |
| name _"name"_          |           |         |             |                  |         |            |
| Default (name not set) |           |         |             |                  |         |            |
* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### strgp_status
| strgp_status Options   | ldmsctl   |         |             | ldmsd_controller |         |            |
|------------------------|-----------|---------|-------------|------------------|---------|------------|
|                        | Assertion | Results | Description | Assertion        | Results | Descripton |
| name _"name"_          |           |         |             |                  |         |            |
| Default (name not set) |           |         |             |                  |         |            |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

### udata_regex
| udata_regex Options | ldmsctl   |         |             | ldmsd_controller |         |            |
|---------------------|-----------|---------|-------------|------------------|---------|------------|
|                     | Assertion | Results | Description | Assertion        | Results | Descripton |
| incr=_" incr"_      |           |         |             |                  |         |            |
| Default (not set)   |           |         |             |                  |         |            |

* **Total Assertions of ldmsctl:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 

## [lsdate](#https://github.com/ovis-hpc/ovis/blob/OVIS-4/ldms/man/lsdate.man)
| Options   | Assertion | Results | Description |
|-----------|-----------|---------|-------------|
| lsdate -s |           |         |             |
| lsdat -l  |           |         |             |

* **Total Assertions:**
    * **Passed:**
    * **Failed:**
    * **Incomplete:** 