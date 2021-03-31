This is the test plan verifies the functionality of the software as a system. These tests run daemons that execute all LDMS plugins and their specific option combinations.  
- All highlighed plugins (in blue) links will redirect you to the plugin section in the [[Configuration Options]] wiki page. This page contains plugin options and their combinations in table format to be tested. 

- If a plugin does not have any options, then only the plugin functionality is to be tested. 
- If the plugin is a sampler without options, then the plugin functionality **and** the base_sampler base class options and it's combinations are to be tested (a table for the base_sampler base class options can be found in the Configuration Options page [[here|Configuration Options#ldms-sampler-base]]).

# Table of Contents
<details><summary>Table of Contents Table</summary>

- [LDMSD](#LDMSD)
  * [Platforms](#platforms)
  * [Plugins](#plugins)
    + [Samplers](#samplers)
    + [Stores](#stores)
    + [Transports](#transports)
    + [Authentications](#authentications)
  * [LDMS APIs](#ldms-apis)
  * [Additional LDMS Functionality](#additional-ldms-functionality)
    + [Aggregator](#aggregator)
    + [Application Stream](#application-stream)
    + [Logging](#logging)
  * [Build and Install](#build-and-install)
- [SOS/DSOS Storage](#sos-dsos-storage)
- [Maestro Daemon Manager](maestro-daemon-manager)
- [Testing Methods and Infrastructure](#testing-methods-and-infrastructure)
  * [GitHub](#github)
  * [Jenkins](#jenkins)
  * [Test Script Repositories](#test-script-repositories)
    

<!-- toc -->
</details>


## Platforms
**This table is used for reference.** 

| platform | SRN systems      | OHPC     | test  | ncore       | interconnect |
|:--------:|:----------------:|:--------:|:-----:|:-----------:|:------------:|
| tx2      | stria            | mayer    |       | 112 ht (2x) | mlx5         |
| tlc22    | skybridge, chama |          | btaco | 16          | mlx4         |
| cts1     | eclipse, ghost   | solo     | cts1x | 72 ht (2x)  | omnipath     |
| cts1+    | attaway          |          |       | 72 ht (2x)  | omnipath     |
| cts1-    | uno              |          |       | 16 ht (2x)  | 1G ethernet  |
| xc/cle6  | mutrino          |          |       |             | aries        |
| xc/cle7  |                  | voltrino |       |             | aries        |
| power9   | vortex           |          |       |             |              |

## Plugins

Test plan for all plugins associated with LDMS such as samplers, storages, transports, etc. across various platforms. 

### Samplers
* Sampler plugins and their option combinations
  * **Tested by:** make installcheck, SNL jenkins

<details><summary>Samplers Table</summary>

| sampler                                                             | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform   | Assertion(s)   | Test Case   |
|---------------------------------------------------------------------|------------|--------------------|--------------------|-----------------------------------------------|-----------|------------------|------------|----------------|-------------|
| Ideal Case                                                          | P          | y                  | y                  | n                                             | *         | y                | L          |                |             |
| [[app_sampler\| Configuration Options#app_sampler]]                 |            |                    |                    | y                                             |           |                  | S          |                |             |
| [[app_info\| Configuration Options#app_info]]                       |            |                    |                    | y                                             |           |                  |            |                |             |
| [[aries_mmr\| Configuration Options#aries_mmr]]                     |            |                    |                    |                                               |           |                  | C          |                |             |
| [[array_example\| Configuration Options#array_example]]             | B          |                    |                    |                                               |           |                  | L          |                |             |
| [[clock \| Configuration Options#clock ]]                           | B          | y                  | n                  | n                                             | MC        | n                | L          |                |             |
| [[cray_power_sampler\| Configuration Options#cray_power_sampler]]   |            |                    |                    |                                               |           |                  | C          |                |             |
| [[cray_system_sampler\| Configuration Options#cray_system_sampler]] |            |                    |                    |                                               |           |                  | C          |                |             |
| [[dstat\| Configuration Options#dstat]]                             | P          | y                  |                    | y                                             |           |                  | L          |                |             |
| [[filesingle \| Configuration Options#filesingle ]]                 | P          | y                  |                    | y                                             |           |                  | L          |                |             |
| [[generic_sampler\| Configuration Options#generic_sampler]]         |            |                    |                    |                                               |           |                  | L          |                |             |
| [[grp_test\| Configuration Options#grp_test]]                       | B          |                    |                    |                                               |           |                  | L          |                |             |
| [[hello_sampler\| Configuration Options#hello_sampler]]             | D          |                    |                    |                                               |           |                  | L          |                |             |
| [[ibm_occ\| Configuration Options#ibm_occ]]                         | P          |                    |                    |                                               |           |                  | I          |                |             |
| [[ibnet\| Configuration Options#ibnet]]                             | R          |                    |                    | n                                             |           |                  | M          |                |             |
| _sampler_                                                           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ | _Assertion(s)_ | _Test Case_ |
| [[job_info\| Configuration Options#job_info]]                       | P          |                    |                    |                                               |           |                  | L          |                |             |
| [[kgnilnd\| Configuration Options#kgnilnd]]                         | P          |                    |                    |                                               |           |                  | C          |                |             |
| [[jobid\| Configuration Options#jobid]]                             | P          |                    |                    | n                                             |           |                  | L          |                |             |
| [[edac\| Configuration Options#edac]]                               | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[lnet_stats\| Configuration Options#lnet_stats]]                   | P          |                    |                    | n                                             |           |                  | L          |                |             |
| [[loadavg\| Configuration Options#loadavg]]                         | P          |                    |                    | n                                             |           |                  | L          |                |             |
| [[lustre2_client\| Configuration Options#lustre2_client]]           | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[llnl-lustre-* \| Configuration Options#llnl-lustre-*]]            | P          |                    |                    | n                                             |           |                  | L          |                |             |
| [[meminfo\| Configuration Options#meminfo]]                         | P          | y                  | n                  | y                                             | MC        | y                | L          |                |             |
| [[msr_interlagos\| Configuration Options#msr_interlagos]]           |            |                    |                    | y                                             |           |                  | C          |                |             |
| [[opa2\| Configuration Options#opa2]]                               | P          |                    |                    | n                                             |           |                  | O          |                |             |
| [[papi_sampler\| Configuration Options#papi_sampler]]               |            |                    |                    | y                                             |           |                  | L          |                |             |
| [[perfevent\| Configuration Options#perfevent]]                     |            |                    |                    |                                               |           |                  | L          |                |             |
| [[procdiskstats\| Configuration Options#procdiskstats]]             |            |                    |                    |                                               |           |                  | L          |                |             |
| _sampler_                                                           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ | _Assertion(s)_ | _Test Case_ |
| [[procinterrupts\| Configuration Options#procinterrupts]]           | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[procnetdev\| Configuration Options#procnetdev]]                   | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[procnfs\| Configuration Options#procnfs]]                         | P          |                    |                    | n                                             |           |                  | L          |                |             |
| [[procstat\| Configuration Options#procstat]]                       | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[sampler_atasmart\| Configuration Options#sampler_atasmart]]       |            |                    |                    |                                               |           |                  | L          |                |             |
| [[shm\| Configuration Options#shm]]                                 | D          |                    |                    | y                                             |           |                  | L          |                |             |
| [[slurm_sampler\| Configuration Options#slurm_sampler]]             | D          |                    |                    |                                               |           |                  | L          |                |             |
| [[switchx\| Configuration Options#switchx]]                         |            |                    |                    |                                               |           |                  |            |                |             |
| [[switchx_eth\| Configuration Options#switchx_eth]]                 |            |                    |                    |                                               |           |                  |            |                |             |
| [[synthetic\| Configuration Options#synthetic]]                     | B          |                    |                    | n                                             |           |                  | L          |                |             |
| [[sysclassib\| Configuration Options#sysclassib]]                   | P          |                    |                    | y                                             |           |                  | M          |                |             |
| [[syspapi\| Configuration Options#syspapi]]                         | P          |                    |                    | y                                             |           |                  | L          |                |             |
| [[test_sampler\| Configuration Options#test_sampler]]               | B          |                    |                    |                                               |           |                  | L          |                |             |
| [[tx2mon\| Configuration Options#tx2mon]]                           | P          | y                  |                    | n                                             |           |                  | T          |                |             |
| [[variable\| Configuration Options#variable]]                       | B          |                    |                    | y                                             |           |                  | L          |                |             |
| [[vmstat\| Configuration Options#vmstat]]                           | P          |                    |                    | y                                             |           |                  | L          |                |             |
| _sampler_                                                           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ | _Assertion(s)_ | _Test Case_ |

**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
- __Assertion(s)__ : Total number of Passed/Failed/Incomplete (P/F/I) assertions for that plugin.
- __Test Case__ : Test case name for the given plugin (row).

</details>

### Stores
* Storage plugin option combinations - Please see [[Configuration Options]].
  * **Tested by:** make installcheck
* Handling and detecting schema name conflicts at store plugins
  * **Tested by:**
<details><summary>Stores Table</summary>

| Platform    | Status       | [[store_csv\| Configuration Options#store_csv]] | [[store_flatfile\| Configuration Options#store_flatfile]] | [[store_function_csv\| Configuration Options#store_function_csv]] | [[store_sos\| Configuration Options#store_sos]] | [[store_rabbitv3\| Configuration Options#store_rabbitkw]] | [[store_rabbitkw\| Configuration Options#store_rabbiv3]] | [[store_app\| Configuration Options#store_app]] | [[store_slurm\| Configuration Options#store_slurm]] |
|-------------|--------------|-------------------------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|-------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------|-------------------------------------------------|-----------------------------------------------------|
| cle7/xc     | loads        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | runs         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | leaks        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | exit leak    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | assertion(s) |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | test case    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
| cle6/xc     | loads        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | runs         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | leak         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | exit leak    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | assertion(s) |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | test case    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
| toss3/tlcc2 | loads        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | runs         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | leaks        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | exit leak    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | assertion(s) |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | test case    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
| toss3/cts1  | loads        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | runs         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | leaks        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | exit leak    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | assertion(s) |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | test case    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
| toss3/cts1+ | loads        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | runs         |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | leaks        |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | exit leak    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | assertion(s) |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |
|             | test case    |                                                 |                                                           |                                                                   |                                                 |                                                           |                                                          |                                                 |                                                     |


</details>

### Transports
* Transport plugin config options
  * **Tested by:** N/A
  * The configuration-only transports have been removed from **ldmsd v4** to
leverage the pluggable authentication capability in LDMS transport.

<details><summary>Transports Table</summary>

| Platform    | Status       | sock | fabric | rdma | ugni |
|-------------|--------------|------|--------|------|------|
| cle7/xc     | loads        |      | n/a    | n/a  |      |
|             | runs         |      | n/a    | n/a  |      |
|             | leaks        |      | n/a    | n/a  |      |
|             | assertion(s) |      |        |      |      |
|             | test case    |      |        |      |      |
| cle6/xc     | loads        |      | n/a    | n/a  | n/a  |
|             | runs         |      | n/a    | n/a  |      |
|             | leaks        |      | n/a    | n/a  |      |
|             | assertion(s) |      |        |      |      |
|             | test case    |      |        |      |      |
| toss3/tlcc2 | loads        |      |        |      |      |
|             | runs         |      |        |      |      |
|             | leaks        |      |        |      |      |
|             | assertion(s) |      |        |      |      |
|             | test case    |      |        |      |      |
| toss3/cts1  | loads        |      |        |      | n/a  |
|             | runs         |      |        |      | n/a  |
|             | leaks        |      |        |      | n/a  |
|             | assertion(s) |      |        |      |      |
|             | test case    |      |        |      |      |
| toss3/cts1+ | loads        |      |        |      | n/a  |
|             | runs         |      |        |      | n/a  |
|             | leaks        |      |        |      | n/a  |
|             | assertion(s) |      |        |      |      |
|             | test case    |      |        |      |      |

</details>

### Authentications
* Authentication plugin options - Please see [[Configuration Options]].
  * **Tested by:** ldms-test, make installcheck
* Interactions with the daemon startup command line
  * **Tested by:**

<details><summary>Authentications Table</summary>

| sampler                                 | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform | Assertion(s) | Test Case |
|-----------------------------------------|------------|--------------------|--------------------|-----------------------------------------------|-----------|------------------|----------|--------------|-----------|
| Ideal Case                              | P          | y                  | y                  | n                                             | *         | y                | L        |              |           |
| [[munge\| Configuration Options#munge]] |            |                    |                    |                                               |           |                  |          |              |           |
| [[naive\| Configuration Options#naive]] |            |                    |                    |                                               |           |                  |          |              |           |
| [[none\| Configuration Options#none]]   |            |                    |                    |                                               |           |                  |          |              |           |
| [[ovis\| Configuration Options#ovis]]   |            |                    |                    |                                               |           |                  |          |              |           |

**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
- __Assertion(s)__ : Total number of Passed/Failed/Incomplete (P/F/I) assertions for that plugin.
- __Test Case__ : Test case name for the given plugin (row).
</details>

## Configuration Options
A list of table(s) containing the plugin-specific options and their combinations can be found on the [[Configuration Options]] wiki page. The links provided in the sampler table above also direct you to this page. 
* New LDMSD configuration language implementation
  * **Tested by:**

## LDMS APIs

<details><summary>LDMS APIs Table</summary>

| API                             | Assertion | Test Case | Description |
|---------------------------------|-----------|-----------|-------------|
| **APIs beginning with _ldms_**  |           |           |             |
| ldms_schema_new                 |           |           |             |
| ldms_schema_delete              |           |           |             |
| ldms_schema_metric_add          |           |           |             |
| ldms_schema_meta_add            |           |           |             |
| ldms_schema_metric_count_get    |           |           |             |
| ldms_schema_metric_array_add    |           |           |             |
| ldms_transaction_begin          |           |           |             |
| ldms_metric_set_u64             |           |           |             |
| ldms_metric_set_u8              |           |           |             |
| ldms_metric_user_data_set       |           |           |             |
| ldms_metric_set_u16             |           |           |             |
| ldms_metric_set_u32             |           |           |             |
| ldms_metric_set_float           |           |           |             |
| ldms_metric_set_double          |           |           |             |
| ldms_metric_array_set_str       |           |           |             |
| ldms_metric_array_set_u8        |           |           |             |
| ldms_metric_array_set_u16       |           |           |             |
| ldms_metric_array_set_u32       |           |           |             |
| ldms_metric_array_set_u64       |           |           |             |
| ldms_metric_array_set_float     |           |           |             |
| ldms_metric_array_set_double    |           |           |             |
| ldms_transaction_end            |           |           |             |
| ldms_init_notify_modified       |           |           |             |
| ldms_notify                     |           |           |             |
| ldms_set_new                    |           |           |             |
| ldms_metric_set                 |           |           |             |
| ldms_init                       |           |           |             |
| ldms_version_get                |           |           |             |
| ldms_xprt_put                   |           |           |             |
| ldms_set_t                      |           |           |             |
| ldms_set_hdr                    |           |           |             |
| ldms_mmap_set                   |           |           |             |
| ldms_set_instance_name_get      |           |           |             |
| ldms_set_by_name                |           |           |             |
| ldms_set_put                    |           |           |             |
| ldms_xprt_new_with_auth         |           |           |             |
| ldms_xprt_put                   |           |           |             |
| ldms_set_info_set               |           |           |             |
| ldms_set_info_get               |           |           |             |
| ldms_transaction_timestamp_get  |           |           |             |
| ldms_transaction_duration_get   |           |           |             |
| ldms_set_producer_name_set      |           |           |             |
| ldms_set_is_consistent          |           |           |             |
| **APIs beginning with _ldmsd_** |           |           |             |
| ldmsd_listen_t                  |           |           |             |
| ldmsd_version_get               |           |           |             |
| ldmsd_plugin_set_first          |           |           |             |
| ldmsd_plugin_set_next           |           |           |             |
| ldmsd_get_plugin                |           |           |             |
| ldmsd_set_tree_lock             |           |           |             |
| ldmsd_set_tree_unlock           |           |           |             |
| ldmsd_get_plugin                |           |           |             |
| ldmsd_set_update_hint_get       |           |           |             |
| ldmsd_set_update_hint_set       |           |           |             |
| ldmsd_set_deregister            |           |           |             |
| ldmsd_task_t                    |           |           |             |
| ldmsd_cfg_unlock                |           |           |             |
| ldmsd_log                       |           |           |             |
| ldmsd_loglevel_to_syslog        |           |           |             |
| ldmsd_str_to_loglevel           |           |           |             |
| ldmsd_loglevel_setd             |           |           |             |
| ldmsd_loglevel_get              |           |           |             |
| ldmsd_prdcr_t                   |           |           |             |
| ldmsd_prdcr_set_t               |           |           |             |
| ldmsd_prdcr_first               |           |           |             |
| ldmsd_prdcr_lock                |           |           |             |
| ldmsd_prdcr_unlock              |           |           |             |
| ldmsd_prdcr_set_ref_get         |           |           |             |
| ldmsd_prdcr_next                |           |           |             |
| ldmsd_prdcr_set_find            |           |           |             |
| ldmsd_prdcr_set_ref_put         |           |           |             |
| ldmsd_is_initialized            |           |           |             |
| ldmsd_loglevel_to_str           |           |           |             |
| ldmsd_myhostname_get            |           |           |             |
| ldmsd_inband_cfg_mask_get       |           |           |             |
| ldmsd_inband_cfg_mask_set       |           |           |             |
| ldmsd_inband_cfg_mask_add       |           |           |             |
| ldmsd_inband_cfg_mask_rm        |           |           |             |
| ldmsd_timeval_diff              |           |           |             |
| ldmsd_strgp_close               |           |           |             |
| ldmsd_mm_status                 |           |           |             |
| ldmsd_open_log                  |           |           |             |
| ldmsd_logrotate                 |           |           |             |
| ldmsd_sec_ctxt_get              |           |           |             |
| ldmsd_version_get               |           |           |             |
| ldmsd_set_tree_lock             |           |           |             |
| ldmsd_set_tree_unlock           |           |           |             |
| ldmsd_plugin_set_list_first     |           |           |             |
| ldmsd_plugin_set_list_next      |           |           |             |
| ldmsd_plugin_set_list_find      |           |           |             |
| ldmsd_set_register              |           |           |             |
| ldmsd_task_init                 |           |           |             |
| ldmsd_task_stop                 |           |           |             |
| ldmsd_task_resched              |           |           |             |
| ldmsd_task_start                |           |           |             |
| ldmsd_task_join                 |           |           |             |
| ldmsd_set_info_origin_enum2str  |           |           |             |
| ldmsd_set_info_get              |           |           |             |
| ldmsd_set_info_delete           |           |           |             |
| ldmsd_start_sampler             |           |           |             |
| ldmsd_oneshot_sample            |           |           |             |
| ldmsd_stop_sampler              |           |           |             |
| ldmsd_listen___del              |           |           |             |
| ldmsd_listen_new                |           |           |             |
| ldmsd_cfgobj_new_with_auth      |           |           |             |
| ldmsd_auth_find                 |           |           |             |
| ldmsd_cfgobj_put                |           |           |             |
| ldmsd_cfgobj_unlock             |           |           |             |
| ldmsd_listen_start              |           |           |             |
| ldmsd_auth_new_with_auth        |           |           |             |
| ldmsd_plugins_usage             |           |           |             |
| ldmsd_linfo                     |           |           |             |
| **Other APIs**                  |           |           |             |
| __sampler_set_info_add          |           |           |             |
| __transaction_end_time_get      |           |           |             |
| listen_on_ldms_xprt             |           |           |             |
| usage                           |           |           |             |
| get_ovis_scheduler              |           |           |             |
| release_ovis_scheduler          |           |           |             |
| kpublish                        |           |           |             |
| k_proc                          |           |           |             |
| publish_kernel                  |           |           |             |
| stop_sampler                    |           |           |             |
| plugin_sampler_cb               |           |           |             |
| resched_task                    |           |           |             |
| start_task                      |           |           |             |
| task_cb_fn                      |           |           |             |
| oneshot_sample_cb               |           |           |             |
| OVIS_EVENT_INIT                 |           |           |             |
</details>

## Additional LDMS Functionality

### Aggregator
* Producer definitions
  * **Tested by:** 
* Updater definitions 
  * **Tested by:**
* Set instance management at producers and at aggregators
  * **Tested by:**
* Handling instance name conflicts 
  * **Tested by:**

<details><summary>Other LDMSD Configurations Table</summary>

| Additional LDMSD Configs                                | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform | Assertion(s) | Test Case |
|---------------------------------------------------------|------------|--------------------|--------------------|-----------------------------------------------|-----------|------------------|----------|--------------|-----------|
| Ideal Case                                              | P          | y                  | y                  | n                                             | *         | y                | L        |              |           |
| [[failover\| Configuration Options#failover]]           | P          |                    |                    |                                               |           |                  | L        |              |           |
| [[setgroup\| Configuration Options#setgroup]]           | P          |                    |                    |                                               |           |                  | L        |              |           |
| [[ctl\| Configuration Options#ldmsctl]]                 | P          |                    |                    |                                               |           |                  | L        |              |           |
| [[controller\| Configuration Options#ldmsd_controller]] | P          |                    |                    |                                               |           |                  | L        |              |           |
| [[lsdate\| Configuration Options#lsdate]]               | P          |                    |                    |                                               |           |                  | L        |              |           |

**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
- __Assertion(s)__ : Total number of Passed/Failed/Incomplete (P/F/I) assertions for that plugin.
- __Test Case__ : Test case name for the given plugin (row).

</details>

<details><summary>ldmsd_controller Commands Table</summary>

| ldmsd_controller Commands                                        | Description                                                                                | Assertion(s) | Pass/Fail/Incomplete |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------|--------------|----------------------|
| load                                                            | Load a Plugin                                                                              |              |                      |
| usage                                                           | Unload a Plugin                                                                            |              |                      |
| term                                                            | Send a configuration command to the specified plugin                                       |              |                      |
| [[config\| Configuration Options#config]]                       | Attributes specific for sampler plugins                                                    |              |                      |
| [[start\| Configuration Options#start]]                         | Start a sampler plugin                                                                     |              |                      |
| stop                                                            | Stop a sampler plugin                                                                      |              |                      |
| [[auth_add\| Configuration Options#auth_add]]                   | Add an authentication domain                                                               |              |                      |
| [[listen\| Configuration Options#listen]]                       | Instruct ldmsd to listen to a port                                                         |              |                      |
| [[prdcr_add\| Configuration Options#prdcr_add]]                 | Add a producer to the aggregator                                                           |              |                      |
| prdcr_del                                                       | Delete a producer from the aggregator                                                      |              |                      |
| [[prdcr_start\| Configuration Options#prdcr_start]]             | Start a producer                                                                           |              |                      |
| [[prdcr_start_regex\| Configuration Options#prdcr_start_regex]] | Start all producers matching a regular expression                                          |              |                      |
| prdcr_stop                                                      | Stop a producer                                                                            |              |                      |
| prdcr_stop_regex                                                | Stop all producers matching a regular expression                                           |              |                      |
| [[prdcr_status\| Configuration Options#prdcr_status]]           | Query producer status                                                                      |              |                      |
| prdcr_subsribe                                                  | Subscribe for stream data from all matching producers                                      |              |                      |
| [[updtr_add\| Configuration Options#updtr_add]]                 | Add an updater process that will periodically sample producer metric sets                  |              |                      |
| updtr_del                                                       | Remove an updater from the configuration                                                   |              |                      |
| [[updtr_match_add\| Configuration Options#updtr_match_add]]     | Add a match condition that specifies the sets to update.                                   |              |                      |
| [[updtr_match_del\| Configuration Options#updtr_match_del]]     | Remove a match condition from the Updater.                                                 |              |                      |
| updtr_prdcr_add                                                 | Add matching producers to an updater policy                                                |              |                      |
| updtr_prdcr_del                                                 | Remove matching producers to an updater policy                                             |              |                      |
| [[updtr_start\| Configuration Options#updtr_start]]             | Start updaters.                                                                            |              |                      |
| updtr_stop                                                      | Stop updaters.                                                                             |              |                      |
| updtr_status                                                    | Query the updater status                                                                   |              |                      |
| [[strgp_add\| Configuration Options#strgp_add]]                 | Create a Storage Policy and open/create the storage instance.                              |              |                      |
| strgp_del                                                       | Remove a Storage Policy                                                                    |              |                      |
| strgp_prdcr_add                                                 | Add a regular expression used to identify the producers this storage policy will apply to. |              |                      |
| strgp_prdcr_del                                                 | Remove a regular expression from the producer match list                                   |              |                      |
| strgp_metric_add                                                | Add the name of a metric to store                                                          |              |                      |
| strgp_metric_del                                                | Remove a metric from the set of stored metrics.                                            |              |                      |
| strgp_start                                                     | Start a storage policy.                                                                    |              |                      |
| [[strgp_stop\| Configuration Options#strgp_stop]]               | Stop a storage policy.                                                                     |              |                      |
| [[strgp_status\| Configuration Options#strgp_status]]           | Query the storage policy status                                                            |              |                      |
| plublish                                                        | Publish data to the named stream                                                           |              |                      |
| subscribe                                                       | Subscribe to a stream                                                                      |              |                      |
| loglevel                                                        | Changing the verbosity level of ldmsd                                                      |              |                      |
| daemon_exit                                                     | Exit the connected LDMS daemon gracefully                                                  |              |                      |
| daemon_status                                                   | Query the connected LDMS daemon status                                                     |              |                      |
| [[status\| Configuration Options#status]]                       | Tell the daemon to dump it's internal state to the log file.                               |              |                      |
| [[help\| Configuration Options#help]]                           | Display the list of available commands                                                     |              |                      |
| udata                                                           | Set the user data value for a metric in a metric set.                                      |              |                      |
| [[udata_regex\| Configuration Options#udata_regex]]             | Set the user data of multiple metrics using regular expression.                            |              |                      |
| version                                                         | Get the LDMS version the running LDMSD is based on.                                        |              |                      |
| ! shell-command                                                 | Launch a subshell to do arbitrary commands                                                 |              |                      |

**Table abbreviations:** 
- __Assertion(s)__ : The assertion number(s) for the given option.
- __Pass/Fail/Incomplete__ : P/F/I - The assertion(s) passed (P), failed (F), or was incomplete (I). If more than one assertion was used for a single option/command, please put the number of passed, failed and incomplete in the same format (i.e. 1/2/0 - 1 Passed/2 Failed/0 Incomplete).
- __Blue Text__ : Commands highlighted in blue contain options and clicking on them will redirect you to a table containing their options and combinations to be tested.

</details>

<details><summary>ldmsctl Commands Table</summary>

| LDMS ldmsctl Commands                                        | Description                                                                                | Assertion(s) | Pass/Fail/Incomplete |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------|--------------|----------------------|
| load                                                            | Load a Plugin                                                                              |              |                      |
| usage                                                           | Unload a Plugin                                                                            |              |                      |
| term                                                            | Send a configuration command to the specified plugin                                       |              |                      |
| [[config\| Configuration Options#config]]                       | Attributes specific for sampler plugins                                                    |              |                      |
| [[start\| Configuration Options#start]]                         | Start a sampler plugin                                                                     |              |                      |
| stop                                                            | Stop a sampler plugin                                                                      |              |                      |
| [[auth_add\| Configuration Options#auth_add]]                   | Add an authentication domain                                                               |              |                      |
| [[listen\| Configuration Options#listen]]                       | Instruct ldmsd to listen to a port                                                         |              |                      |
| [[prdcr_add\| Configuration Options#prdcr_add]]                 | Add a producer to the aggregator                                                           |              |                      |
| prdcr_del                                                       | Delete a producer from the aggregator                                                      |              |                      |
| [[prdcr_start\| Configuration Options#prdcr_start]]             | Start a producer                                                                           |              |                      |
| [[prdcr_start_regex\| Configuration Options#prdcr_start_regex]] | Start all producers matching a regular expression                                          |              |                      |
| prdcr_stop                                                      | Stop a producer                                                                            |              |                      |
| prdcr_stop_regex                                                | Stop all producers matching a regular expression                                           |              |                      |
| [[prdcr_status\| Configuration Options#prdcr_status]]           | Query producer status                                                                      |              |                      |
| prdcr_subsribe                                                  | Subscribe for stream data from all matching producers                                      |              |                      |
| [[updtr_add\| Configuration Options#updtr_add]]                 | Add an updater process that will periodically sample producer metric sets                  |              |                      |
| updtr_del                                                       | Remove an updater from the configuration                                                   |              |                      |
| [[updtr_match_add\| Configuration Options#updtr_match_add]]     | Add a match condition that specifies the sets to update.                                   |              |                      |
| [[updtr_match_del\| Configuration Options#updtr_match_del]]     | Remove a match condition from the Updater.                                                 |              |                      |
| updtr_prdcr_add                                                 | Add matching producers to an updater policy                                                |              |                      |
| updtr_prdcr_del                                                 | Remove matching producers to an updater policy                                             |              |                      |
| [[updtr_start\| Configuration Options#updtr_start]]             | Start updaters.                                                                            |              |                      |
| updtr_stop                                                      | Stop updaters.                                                                             |              |                      |
| updtr_status                                                    | Query the updater status                                                                   |              |                      |
| [[strgp_add\| Configuration Options#strgp_add]]                 | Create a Storage Policy and open/create the storage instance.                              |              |                      |
| strgp_del                                                       | Remove a Storage Policy                                                                    |              |                      |
| strgp_prdcr_add                                                 | Add a regular expression used to identify the producers this storage policy will apply to. |              |                      |
| strgp_prdcr_del                                                 | Remove a regular expression from the producer match list                                   |              |                      |
| strgp_metric_add                                                | Add the name of a metric to store                                                          |              |                      |
| strgp_metric_del                                                | Remove a metric from the set of stored metrics.                                            |              |                      |
| strgp_start                                                     | Start a storage policy.                                                                    |              |                      |
| [[strgp_stop\| Configuration Options#strgp_stop]]               | Stop a storage policy.                                                                     |              |                      |
| [[strgp_status\| Configuration Options#strgp_status]]           | Query the storage policy status                                                            |              |                      |
| plublish                                                        | Publish data to the named stream                                                           |              |                      |
| subscribe                                                       | Subscribe to a stream                                                                      |              |                      |
| loglevel                                                        | Changing the verbosity level of ldmsd                                                      |              |                      |
| daemon_exit                                                     | Exit the connected LDMS daemon gracefully                                                  |              |                      |
| daemon_status                                                   | Query the connected LDMS daemon status                                                     |              |                      |
| [[status\| Configuration Options#status]]                       | Tell the daemon to dump it's internal state to the log file.                               |              |                      |
| [[help\| Configuration Options#help]]                           | Display the list of available commands                                                     |              |                      |
| udata                                                           | Set the user data value for a metric in a metric set.                                      |              |                      |
| [[udata_regex\| Configuration Options#udata_regex]]             | Set the user data of multiple metrics using regular expression.                            |              |                      |
| version                                                         | Get the LDMS version the running LDMSD is based on.                                        |              |                      |
| ! shell-command                                                 | Launch a subshell to do arbitrary commands                                                 |              |                      |

**Table abbreviations:** 
- __Assertion(s)__ : The assertion number(s) for the given option.
- __Pass/Fail/Incomplete__ : P/F/I - The assertion(s) passed (P), failed (F), or was incomplete (I). If more than one assertion was used for a single option/command, please put the number of passed, failed and incomplete in the same format (i.e. 1/2/0 - 1 Passed/2 Failed/0 Incomplete).
- __Blue Text__ : Commands highlighted in blue contain options and clicking on them will redirect you to a table containing their options and combinations to be tested.

</details>


### Application Stream 
* Application stream data processing
  * **Tested by:**
* Ingesting stream data to SOS store
  * **Tested by:**

### Logging
* Readability and utility of ldmsd error messages intended for admins/users
  * Reviewed by:
* Logging daemon events and interactions with log rotation methods
  * **Tested by:**

## Build and Install
<details><summary>Plugin Build & Install Options Table</summary>

### Configuration Options

* Below is the table containing the configuration options across various platforms for OVIS Build & Install (via Jenkins). More information about the specific enabled/disabled plugin options for each category can be found in the existing [Gitlab test script repository](https://gitlab-ex.sandia.gov/baallan/ovis-jenkins/-/tree/master/public/sandia)



| Plugin Enable/Disable                                                                             | Default Enabled/Disabled (E/D) | --enable or --with  | --disable            | Assertion(s) | Test Case |
|---------------------------------------------------------------------------------------------------|--------------------------------|---------------------|----------------------|--------------|-----------|
| **TOP LEVEL OPTIONS**                                                                             |                                |                     |                      |              |           |
| --enable\|disable-rpath                                                                           | D                              | N/A - do not enable |                      |              |           |
| --enable\|disable-ldms                                                                            | E                              |                     | N/A - do not disable |              |           |
| --enable\|disable-sos                                                                             | D                              |                     |                      |              |           |
| --enable\|disable-ocm                                                                             | D                              | N/A - do not enable |                      |              |           |
| --enable\|disable-baler                                                                           | D                              | N/A - do not enable |                      |              |           |
| --enable\|disable-meminfo                                                                         | D                              | N/A - do not enable |                      |              |           |
| --enable\|disable-komondor                                                                        | D                              | N/A - do not enable |                      |              |           |
| **OVIS_LIB LEVEL OPTIONS**                                                                      |                                |                     |                      |              |           |
| --enable\|disable-auth                                                                            | E                              |                     |                      |              |           |
| --enable\|disable-sock                                                                            | E                              |                     |                      |              |           |
| --enable\|disable-rdma                                                                            | D                              |                     |                      |              |           |
| --enable\|disable-ugni                                                                            | D                              |                     |                      |              |           |
| **LDMS LEVEL OPTIONS**                                                                            |                                |                     |                      |              |           |
| --enable\|disable-ovis_auth                                                                       | E                              |                     |                      |              |           |
| --enable\|disable-python                                                                          | E - if python and cython exist |                     |                      |              |           |
| --enable\|disable-readline                                                                        | D                              |                     |                      |              |           |
| --with-libevent \[=path\]                                                                         | N/A                            |                     |                      |              |           |
| --with-libevent                                                                                   | N/A                            |                     |                      |              |           |
| **Generic Sampler Options**                                                                       |                                |                     |                      |              |           |
| --enable\|disable-meminfo                                                                         | E                              |                     |                      |              |           |
| --enable\|disable-procinterrupts                                                                  | E                              |                     |                      |              |           |
| --enable\|disable-procnfs                                                                         | E                              |                     |                      |              |           |
| --enable\|disable-procnetdev                                                                      | E                              |                     |                      |              |           |
| --enable\|disable-vmstat                                                                          | E                              |                     |                      |              |           |
| --enable\|disable-lustre                                                                          | E                              |                     |                      |              |           |
| **Cray-specific Sampler Options**                                                                 |                                |                     |                      |              |           |
| --enable\|disable-kgnilnd                                                                         | D                              |                     |                      |              |           |
| --enable\|disable-cray_system_sampler                                                             | D                              |                     |                      |              |           |
| --enable\|disable-cray_system_sampler (--enable-gemini-gpcdr)                                     | D                              |                     |                      |              |           |
| --enable\|disable-cray_system_sampler(--enable\|disable-aries-gpcdr)                              | D                              |                     |                      |              |           |
| --enable\|disable-cray_system_sampler (--enable-gemini-gpcdr;--enable\|disable-aries-gpcdr)       |                                |                     |                      |              |           |
| --enable\|disable-cray-nvidia OR --with-cray-nvidia-inc [=path] (only with cray_gemini_r_sampler) | D                              |                     |                      |              |           |
| --with-rca \[=path\]                                                                              | N/A                            |                     |                      |              |           |
| --with-rca                                                                                        | N/A                            |                     |                      |              |           |
| --with-krca \[=path\]                                                                             | N/A                            |                     |                      |              |           |
| --with-cray-hss-devel \[=path\]                                                                   | N/A                            |                     |                      |              |           |
| --with-cray-hss-devel                                                                             | N/A                            |                     |                      |              |           |
| --enable\|disable-aries-mmr (--with-aries-libgpcd LIBDIR, INCDIR)                                 | D                              |                     |                      |              |           |
| **STORE OPTIONS**                                                                                 |                                |                     |                      |              |           |
| --enable\|disable-csv                                                                             | E                              |                     |                      |              |           |
| --enable\|disable-sos                                                                             | D                              |                     |                      |              |           |

</details>

* Build process
  * **Tested by:** github actions, SNL jenkins
* Install process
  * **Tested by:** github actions, SNL jenkins
* RPM package process for specific platforms and platform families
  * **Tested by:** SNL jenkins, SNL OBS
* Configuration with various build option combinations
  * **Tested by:** github actions, SNL jenkins
* Configuration with various build option combinations
  * **Tested by:** github actions, SNL jenkins

# SOS/DSOS storage
* DSOS configuration
  * **Tested by:**
* DSOS scaling
  * **Tested by:**
* DSOS version compatibility
  * **Tested by:**
* DSOS query language(s)
  * **Tested by:**
# Maestro daemon manager
* aggregator balancing
  * **Tested by:**
* sampler daemon schedule change
  * **Tested by:**
* sampler daemon metrics reconfiguration
  * **Tested by:**
