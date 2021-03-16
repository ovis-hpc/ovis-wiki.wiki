This is the test plan for all parts of LDMS

<details><summary>Table Of Contents</summary>
<p>

- [LDMSD](#LDMSD)
  * [Plugins](#plugins)
    + [Platforms](#platforms)
    + [Samplers](#samplers)
    + [Stores](#stores)
    + [Transports](#transports)
    + [Authentications](#authentications)
  * [Configuration-Files](#configuration-files)
    + [Sampler](#sampler)
    + [Aggregator](#aggregator)
    + [Storage](#storage)
    + [Transport](#transport)
    + [Authentication](#authentication)
  * [Application Stream](#application-stream)
  * [Logging](#logging)
  * [Build and Install](#build-and-install)
- [SOS/DSOS Storage](#sos-dsos-storage)
- [Maestro Daemon Manager](maestro-daemon-manager)
- [Testing Methods and Infrastructure](#testing-methods-and-infrastructure)
  * [GitHub](#github)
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

[[app_sampler | Sampler Configuration Options#app_sampler]]  
### Samplers
| sampler             | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform   |
|:-------------------:|:----------:|:------------------:|:------------------:|:---------------------------------------------:|:---------:|:----------------:|:----------:|
| Ideal Case          | P          | y                  | y                  | n                                             | *         | y                | L          |
| [[app_sampler\| Sampler Configuration Options#app_sampler]]         |            |                    |                    | y                                             |           |                  | S          |
| [[app_info\| Sampler Configuration Options#app_info]]             |            |                    |                    | y                                             |           |                  |            |
| [[aries_mmr\| Sampler Configuration Options#aries_mmr]]          |            |                    |                    |                                               |           |                  | C          |
| [[array_example\| Sampler Configuration Options#array_example]]       | B          |                    |                    |                                               |           |                  | L          |
| [[clock \| Sampler Configuration Options#clock ]]              | B          | y                  | n                  | n                                             | MC        | n                | L          |
| [[cray_power_sampler\| Sampler Configuration Options#cray_power_sampler]]  |            |                    |                    |                                               |           |                  | C          |
| [[cray_system_sampler\| Sampler Configuration Options#cray_system_sampler]] |            |                    |                    |                                               |           |                  | C          |
| [[dstat\| Sampler Configuration Options#dstat]]            | P          | y                  |                    | y                                             |           |                  | L          |
| [[filesingle \| Sampler Configuration Options#filesingle ]]         | P          | y                  |                    | y                                             |           |                  | L          |
| [[generic_sampler\| Sampler Configuration Options#generic_sampler]]     |            |                    |                    |                                               |           |                  | L          |
| [[grp_test\| Sampler Configuration Options#grp_test]]            | B          |                    |                    |                                               |           |                  | L          |
| [[hello_sampler\| Sampler Configuration Options#hello_sampler]]       | D          |                    |                    |                                               |           |                  | L          |
| [[ibm_occ\| Sampler Configuration Options#ibm_occ]]            | P          |                    |                    |                                               |           |                  | I          |
| [[ibnet\| Sampler Configuration Options#ibnet]]               | R          |                    |                    | n                                             |           |                  | M          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| [[job_info\| Sampler Configuration Options#job_info]]            | P          |                    |                    |                                               |           |                  | L          |
| [[kgnilnd\| Sampler Configuration Options#kgnilnd]]             | P          |                    |                    |                                               |           |                  | C          |
| [[jobid\| Sampler Configuration Options#jobid]]               | P          |                    |                    | n                                             |           |                  | L          |
| [[edac\| Sampler Configuration Options#edac]]                | P          |                    |                    | y                                             |           |                  | L          |
| [[lnet_stats\| Sampler Configuration Options#lnet_stats]]          | P          |                    |                    | n                                             |           |                  | L          |
| [[loadavg\| Sampler Configuration Options#loadavg]]             | P          |                    |                    | n                                             |           |                  | L          |
| [[lustre2_client\| Sampler Configuration Options#lustre2_client]]      | P          |                    |                    | y                                             |           |                  | L          |
| [[llnl-lustre-* \| Sampler Configuration Options#llnl-lustre-*]]       | P          |                    |                    | n                                             |           |                  | L          |
| [[meminfo\| Sampler Configuration Options#meminfo]]             | P          | y                  | n                  | y                                             | MC        | y                | L          |
| [[msr_interlagos\| Sampler Configuration Options#msr_interlagos]]      |            |                    |                    | y                                             |           |                  | C          |
| [[opa2\| Sampler Configuration Options#opa2]]                | P          |                    |                    | n                                             |           |                  | O          |
| [[papi_sampler\| Sampler Configuration Options#papi_sampler]]        |            |                    |                    | y                                             |           |                  | L          |
| [[perfevent\| Sampler Configuration Options#perfevent]]          |            |                    |                    |                                               |           |                  | L          |
| [[procdiskstats\| Sampler Configuration Options#procdiskstats]]       |            |                    |                    |                                               |           |                  | L          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| [[procinterrupts\| Sampler Configuration Options#procinterrupts]]      | P          |                    |                    | y                                             |           |                  | L          |
| [[procnetdev\| Sampler Configuration Options#procnetdev]]          | P          |                    |                    | y                                             |           |                  | L          |
| [[procnfs\| Sampler Configuration Options#procnfs]]             | P          |                    |                    | n                                             |           |                  | L          |
| [[procstat\| Sampler Configuration Options#procstat]]            | P          |                    |                    | y                                             |           |                  | L          |
| [[sampler_atasmart\| Sampler Configuration Options#sampler_atasmart]]    |            |                    |                    |                                               |           |                  | L          |
| [[shm\| Sampler Configuration Options#shm]]                 | D          |                    |                    | y                                             |           |                  | L          |
| [[slurm_sampler\| Sampler Configuration Options#slurm_sampler]]       | D          |                    |                    |                                               |           |                  | L          |
| [[switchx\| Sampler Configuration Options#switchx]]             |            |                    |                    |                                               |           |                  |            |
| [[switchx_eth\| Sampler Configuration Options#switchx_eth]]         |            |                    |                    |                                               |           |                  |            |
| [[synthetic\| Sampler Configuration Options#synthetic]]           | B          |                    |                    | n                                             |           |                  | L          |
| [[sysclassib\| Sampler Configuration Options#sysclassib]]          | P          |                    |                    | y                                             |           |                  | M          |
| [[syspapi\| Sampler Configuration Options#syspapi]]             | P          |                    |                    | y                                             |           |                  | L          |
| [[test_sampler\| Sampler Configuration Options#test_sampler]]        | B          |                    |                    |                                               |           |                  | L          |
| [[tx2mon\| Sampler Configuration Options#tx2mon]]              | P          | y                  |                    | n                                             |           |                  | T          |
| [[variable\| Sampler Configuration Options#variable]]            | B          |                    |                    | y                                             |           |                  | L          |
| [[vmstat\| Sampler Configuration Options#vmstat]]              | P          |                    |                    | y                                             |           |                  | L          |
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

### Authentications


## Configuration Files

* New LDMSD configuration language implementation
  * Tested by:
### Sampler
* Sampler plugins and their option combinations
  * Tested by: make installcheck, SNL jenkins
List of option combination table(s) for each sampler configuration file can be found on the [[Sampler Configuration Options]] wiki page. The links provided in the sampler table above also direct you to this page. 

### Aggregator
* Producer definitions
  * Tested by: 
* Updater definitions 
  * Tested by:
* Set instance management at producers and at aggregators
  * Tested by:
* Handling instance name conflicts 
  * Tested by:
### Storage
* Storage plugin option combinations
  * Tested by: make installcheck
* Handling and detecting schema name conflicts at store plugins
  * Tested by:
### Transport
* Transport plugin option combinations
  * Tested by:
### Authentication
* Authentication plugin options
  * Tested by: ldms-test, make installcheck
* Interactions with the daemon startup command line
  * Tested by:
### Arrays
* Set arrays
  * Tested by: ldms-test

### Application Stream 
Application stream data processing
  * Tested by:
* Ingesting stream data to SOS store
  * Tested by:

## Logging
* Readability and utility of ldmsd error messages intended for admins/users
  * Reviewed by:
* Logging daemon events and interactions with log rotation methods
  * Tested by:

## Build and Install
 
* Build process
  * Tested by: github actions, SNL jenkins
* Install process
  * Tested by: github actions, SNL jenkins
* RPM package process for specific platforms and platform families
  * Tested by: SNL jenkins, SNL OBS
* Configuration with various build option combinations
  * Tested by: github actions, SNL jenkins
* Configuration with various build option combinations
  * Tested by: github actions, SNL jenkins

# SOS/DSOS storage
* DSOS configuration
  * Tested by:
* DSOS scaling
  * Tested by:
* DSOS version compatibility
  * Tested by:
* DSOS query language(s)
  * Tested by:
# Maestro daemon manager
* aggregator balancing
  * Tested by:
* sampler daemon schedule change
  * Tested by:
* sampler daemon metrics reconfiguration
  * Tested by:

# Testing Methods and Infrastructure
## GitHub
### Pull Request Actions
### Push Request Actions
## Jenkins
## Test Script Repositories
## System Verification Testing

# LDMS Visualization
## Grafana
