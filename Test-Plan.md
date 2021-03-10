This is the test plan for all parts of LDMS

<details><summary>Table Of Contents</summary>
<p>

- [LDMSD](#LDMSD)
  * [Plugins](#plugins)
    + [Platforms](#platforms)
    + [Samplers](#samplers)
    + [Stores](#stores)
    + [Transports](#transports)
    + [Authentication](#authentication)
       + [Options](#options)
       + [Interaction with Daemons](#Interaction-with-Daemons)
  * [Configuration Files](#configuration-files)
    + [Sampler](#sampler)
    + [Aggregator](#aggregator)
       + [Producer Definitions](#producer-definitions)
       + [Updater Definitions](#updater-definitions)
       + [Instance Name](#intance-name)
    + [Storage](#storage)
       + [Schema Name](#shema-name)
    + [Language Implementation](#language-implementation)
  * [Application Stream](#application-stream)
    + [Data Processing](#data-processing)
    + [SOS Implementation](#sos-implementation)
  * [Logging](#logging)
       + [Error Messages](#error-messages)
       + [Log Rotation Interactions](#log-rotation-interactions)
  * [Build and Install](#build-and-install)
       + [Make](#Make)
       + [RPM Packaging](#RPM-packaging)
  * [Arrays](#arrays)
- [Testing Methods and Infrastructure](#testing-methods-and-infrastructure)
  * [Github](#github)
    + [Pull Request Actions](#pull-request-actions)
    + [Push Request Actions](#push-request-actions)
  * [Jenkins](#jenkins)
  * [Test Script Repositories](#test-script-repositories)
  * [System Verification Testing](#system-verification-testing)

- [LDMS Visualization](#LDMS-Visualization)
  * [Grafana](#grafana)
    + [Sub-sub-heading](#)

<!-- toc -->
</p>
</details>

# LDMSD

Test plan for LDMSD.

## Plugins

Plan to test all plugins associated with LDMS such as samplers, storages, transports, etc. and the platforms to test on. Each plugin category will have it's own table layout.
### Platforms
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


### Samplers
| sampler             | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform   |
|:-------------------:|:----------:|:------------------:|:------------------:|:---------------------------------------------:|:---------:|:----------------:|:----------:|
| Ideal Case          | P          | y                  | y                  | n                                             | *         | y                | L          |
| app_sampler         |            |                    |                    | y                                             |           |                  | S          |
| appinfo             |            |                    |                    | y                                             |           |                  |            |
| aries_mmr           |            |                    |                    |                                               |           |                  | C          |
| array_example       | B          |                    |                    |                                               |           |                  | L          |
| clock               | B          | y                  | n                  | n                                             | MC        | n                | L          |
| cray_power_sampler  |            |                    |                    |                                               |           |                  | C          |
| cray_system_sampler |            |                    |                    |                                               |           |                  | C          |
| dstat               | P          | y                  |                    | y                                             |           |                  | L          |
| filesingle          | P          | y                  |                    | y                                             |           |                  | L          |
| generic_sampler     |            |                    |                    |                                               |           |                  | L          |
| grp_test            | B          |                    |                    |                                               |           |                  | L          |
| hello_sampler       | D          |                    |                    |                                               |           |                  | L          |
| ibm_occ             | P          |                    |                    |                                               |           |                  | I          |
| ibnet               | R          |                    |                    | n                                             |           |                  | M          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| job_info            | P          |                    |                    |                                               |           |                  | L          |
| kgnilnd             | P          |                    |                    |                                               |           |                  | C          |
| jobid               | P          |                    |                    | n                                             |           |                  | L          |
| edac                | P          |                    |                    | y                                             |           |                  | L          |
| lnet_stats          | P          |                    |                    | n                                             |           |                  | L          |
| loadavg             | P          |                    |                    | n                                             |           |                  | L          |
| lustre2_client      | P          |                    |                    | y                                             |           |                  | L          |
| llnl-lustre-*       | P          |                    |                    | n                                             |           |                  | L          |
| meminfo             | P          | y                  | n                  | y                                             | MC        | y                | L          |
| msr_interlagos      |            |                    |                    | y                                             |           |                  | C          |
| opa2                | P          |                    |                    | n                                             |           |                  | O          |
| papi_sampler        |            |                    |                    | y                                             |           |                  | L          |
| perfevent           |            |                    |                    |                                               |           |                  | L          |
| procdiskstats       |            |                    |                    |                                               |           |                  | L          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| procinterrupts      | P          |                    |                    | y                                             |           |                  | L          |
| procnetdev          | P          |                    |                    | y                                             |           |                  | L          |
| procnfs             | P          |                    |                    | n                                             |           |                  | L          |
| procstat            | P          |                    |                    | y                                             |           |                  | L          |
| sampler_atasmart    |            |                    |                    |                                               |           |                  | L          |
| shm                 | D          |                    |                    | y                                             |           |                  | L          |
| slurm_sampler       | D          |                    |                    |                                               |           |                  | L          |
| switchx             |            |                    |                    |                                               |           |                  |            |
| switchx_eth         |            |                    |                    |                                               |           |                  |            |
| synthetic           | B          |                    |                    | n                                             |           |                  | L          |
| sysclassib          | P          |                    |                    | y                                             |           |                  | M          |
| syspapi             | P          |                    |                    | y                                             |           |                  | L          |
| test_sampler        | B          |                    |                    |                                               |           |                  | L          |
| tx2mon              | P          | y                  |                    | n                                             |           |                  | T          |
| variable            | B          |                    |                    | y                                             |           |                  | L          |
| vmstat              | P          |                    |                    | y                                             |           |                  | L          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |


Table abbreviations: 
__Generic__: y,Y- yes, n,N- no.
__Tested by__: MC- make check/make installcheck; LT- ldms-test.
__Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
__Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
__Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.

### Stores
| Plugin             | cle7/xc |      |       |           | cle6/xc                          |      |      |           | toss3/tlcc2 |      |       |                                                       | toss3/cts1 |      |       |           | toss3/cts1+ |      |       |           |
|:------------------:|:-------:|:----:|:-----:|:---------:|:--------------------------------:|:----:|:----:|:---------:|:-----------:|:----:|:-----:|:-----------------------------------------------------:|:----------:|:----:|:-----:|:---------:|:-----------:|:----:|:-----:|:---------:|
|                    | loads   | runs | leaks | exit leak | loads                            | runs | leak | exit leak | loads       | runs | leaks | exit leak                                             | loads      | runs | leaks | exit leak | loads       | runs | leaks | exit leak |
| store_csv          | y       | y    | n     | n/a       | y                                | y    | n    | n/a       | y           | y    | n     |                                                       | y          | y    |       |           | y           | y    |       |           |
| store_flatfile     | y       | y    | n     | n/a       | y                                | y    | n    | n/a       | y           | y    | y     | Fail: file ...store/node/meminfo-flatfile not created |            | y    |       |           | y           | y    |       |           |
| store_function_csv | y       | y    | n     | n/a       | ovis-lib-configvars.sh not found |      |      |           | y           | y    |       |                                                       | y          | y    |       |           | y           | y    |       |           |
| store_sos          |         |      |       |           |                                  |      |      |           |             |      |       |                                                       |            |      |       |           |             |      |       |           |
| x                  |         |      |       |           |                                  |      |      |           |             |      |       |                                                       |            |      |       |           |             |      |       |           |

### Transports
| Plugin | cle7/xc |      |       | cle6/xc |      |       | toss3/tlcc2 |      |       | toss3/cts1 |      |       | toss3/cts1+ |      |       |
|:------:|:-------:|:----:|:-----:|:-------:|:----:|:-----:|:-----------:|:----:|:-----:|:----------:|:----:|:-----:|:-----------:|:----:|:-----:|
|        | loads   | runs | leaks | loads   | runs | leaks | loads       | runs | leaks | loads      | runs | leaks | loads       | runs | leaks |
| sock   |         |      |       |         |      |       |             |      |       |            |      |       |             |      |       |
| fabric | n/a     | n/a  | n/a   | n/a     | n/a  | n/a   |             |      |       |            |      |       |             |      |       |
| rdma   | n/a     | n/a  | n/a   | n/a     | n/a  | n/a   |             |      |       |            |      |       |             |      |       |
| ugni   |         |      |       | n/a     |      |       |             |      |       | n/a        | n/a  | n/a   | n/a         | n/a  | n/a   |
