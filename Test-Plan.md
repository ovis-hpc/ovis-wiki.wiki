This is the test plan for all parts of **LDMS**

<details><summary>Table Of Contents</summary>

- [LDMSD](#LDMSD)
  * [Plugins](#plugins)
    + [Platforms](#platforms)
    + [Samplers](#samplers)
    + [Stores](#stores)
    + [Transports](#transports)
    + [Authentications](#authentications)
  * [Configuration Options](#configuration-Options)
    + [Sampler](#sampler)
    + [Aggregator](#aggregator)
    + [Storage](#storage)
    + [Transport](#transport)
    + [Authentication](#authentication)
  * [Additional LDMSD Functionality](#addtional-ldmsd-functionality)
    + [Controller](#controller)
    + [Failover](#failover)
    + [SetGroup](#setgroup)
    + [Arrays](#arrays)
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
<details><summary>Table of Samplers</summary>

| sampler             | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform   |
|:-------------------:|:----------:|:------------------:|:------------------:|:---------------------------------------------:|:---------:|:----------------:|:----------:|
| Ideal Case          | P          | y                  | y                  | n                                             | *         | y                | L          |
| [[app_sampler\| Configuration Options#app_sampler]]         |            |                    |                    | y                                             |           |                  | S          |
| [[app_info\| Configuration Options#app_info]]             |            |                    |                    | y                                             |           |                  |            |
| [[aries_mmr\| Configuration Options#aries_mmr]]          |            |                    |                    |                                               |           |                  | C          |
| [[array_example\| Configuration Options#array_example]]       | B          |                    |                    |                                               |           |                  | L          |
| [[clock \| Configuration Options#clock ]]              | B          | y                  | n                  | n                                             | MC        | n                | L          |
| [[cray_power_sampler\| Configuration Options#cray_power_sampler]]  |            |                    |                    |                                               |           |                  | C          |
| [[cray_system_sampler\| Configuration Options#cray_system_sampler]] |            |                    |                    |                                               |           |                  | C          |
| [[dstat\| Configuration Options#dstat]]            | P          | y                  |                    | y                                             |           |                  | L          |
| [[filesingle \| Configuration Options#filesingle ]]         | P          | y                  |                    | y                                             |           |                  | L          |
| [[generic_sampler\| Configuration Options#generic_sampler]]     |            |                    |                    |                                               |           |                  | L          |
| [[grp_test\| Configuration Options#grp_test]]            | B          |                    |                    |                                               |           |                  | L          |
| [[hello_sampler\| Configuration Options#hello_sampler]]       | D          |                    |                    |                                               |           |                  | L          |
| [[ibm_occ\| Configuration Options#ibm_occ]]            | P          |                    |                    |                                               |           |                  | I          |
| [[ibnet\| Configuration Options#ibnet]]               | R          |                    |                    | n                                             |           |                  | M          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| [[job_info\| Configuration Options#job_info]]            | P          |                    |                    |                                               |           |                  | L          |
| [[kgnilnd\| Configuration Options#kgnilnd]]             | P          |                    |                    |                                               |           |                  | C          |
| [[jobid\| Configuration Options#jobid]]               | P          |                    |                    | n                                             |           |                  | L          |
| [[edac\| Configuration Options#edac]]                | P          |                    |                    | y                                             |           |                  | L          |
| [[lnet_stats\| Configuration Options#lnet_stats]]          | P          |                    |                    | n                                             |           |                  | L          |
| [[loadavg\| Configuration Options#loadavg]]             | P          |                    |                    | n                                             |           |                  | L          |
| [[lustre2_client\| Configuration Options#lustre2_client]]      | P          |                    |                    | y                                             |           |                  | L          |
| [[llnl-lustre-* \| Configuration Options#llnl-lustre-*]]       | P          |                    |                    | n                                             |           |                  | L          |
| [[meminfo\| Configuration Options#meminfo]]             | P          | y                  | n                  | y                                             | MC        | y                | L          |
| [[msr_interlagos\| Configuration Options#msr_interlagos]]      |            |                    |                    | y                                             |           |                  | C          |
| [[opa2\| Configuration Options#opa2]]                | P          |                    |                    | n                                             |           |                  | O          |
| [[papi_sampler\| Configuration Options#papi_sampler]]        |            |                    |                    | y                                             |           |                  | L          |
| [[perfevent\| Configuration Options#perfevent]]          |            |                    |                    |                                               |           |                  | L          |
| [[procdiskstats\| Configuration Options#procdiskstats]]       |            |                    |                    |                                               |           |                  | L          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |
| [[procinterrupts\| Configuration Options#procinterrupts]]      | P          |                    |                    | y                                             |           |                  | L          |
| [[procnetdev\| Configuration Options#procnetdev]]          | P          |                    |                    | y                                             |           |                  | L          |
| [[procnfs\| Configuration Options#procnfs]]             | P          |                    |                    | n                                             |           |                  | L          |
| [[procstat\| Configuration Options#procstat]]            | P          |                    |                    | y                                             |           |                  | L          |
| [[sampler_atasmart\| Configuration Options#sampler_atasmart]]    |            |                    |                    |                                               |           |                  | L          |
| [[shm\| Configuration Options#shm]]                 | D          |                    |                    | y                                             |           |                  | L          |
| [[slurm_sampler\| Configuration Options#slurm_sampler]]       | D          |                    |                    |                                               |           |                  | L          |
| [[switchx\| Configuration Options#switchx]]             |            |                    |                    |                                               |           |                  |            |
| [[switchx_eth\| Configuration Options#switchx_eth]]         |            |                    |                    |                                               |           |                  |            |
| [[synthetic\| Configuration Options#synthetic]]           | B          |                    |                    | n                                             |           |                  | L          |
| [[sysclassib\| Configuration Options#sysclassib]]          | P          |                    |                    | y                                             |           |                  | M          |
| [[syspapi\| Configuration Options#syspapi]]             | P          |                    |                    | y                                             |           |                  | L          |
| [[test_sampler\| Configuration Options#test_sampler]]        | B          |                    |                    |                                               |           |                  | L          |
| [[tx2mon\| Configuration Options#tx2mon]]              | P          | y                  |                    | n                                             |           |                  | T          |
| [[variable\| Configuration Options#variable]]            | B          |                    |                    | y                                             |           |                  | L          |
| [[vmstat\| Configuration Options#vmstat]]              | P          |                    |                    | y                                             |           |                  | L          |
| _sampler_           | _status_   | _terminates_       | _2nd_              | _conflicting_                                 | _tested_  | _sampler_base_   | _platform_ |

**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
</details>

### Stores
<details><summary>Table of Stores</summary>

| Plugin             | cle7/xc |      |       |           | cle6/xc                          |      |      |           | toss3/tlcc2 |      |       |                                                       | toss3/cts1 |      |       |           | toss3/cts1+ |      |       |           |
|:------------------:|:-------:|:----:|:-----:|:---------:|:--------------------------------:|:----:|:----:|:---------:|:-----------:|:----:|:-----:|:-----------------------------------------------------:|:----------:|:----:|:-----:|:---------:|:-----------:|:----:|:-----:|:---------:|
|                    | loads   | runs | leaks | exit leak | loads                            | runs | leak | exit leak | loads       | runs | leaks | exit leak                                             | loads      | runs | leaks | exit leak | loads       | runs | leaks | exit leak |
| [[store_csv\| Configuration Options#store_csv]]          | y       | y    | n     | n/a       | y                                | y    | n    | n/a       | y           | y    | n     |                                                       | y          | y    |       |           | y           | y    |       |           |
| [[store_flatfile\| Configuration Options#store_flatfile]]     | y       | y    | n     | n/a       | y                                | y    | n    | n/a       | y           | y    | y     | Fail: file ...store/node/meminfo-flatfile not created |            | y    |       |           | y           | y    |       |           |
| [[store_function_csv\| Configuration Options#store_function_csv]] | y       | y    | n     | n/a       | ovis-lib-configvars.sh not found |      |      |           | y           | y    |       |                                                       | y          | y    |       |           | y           | y    |       |           |
| [[store_sos\| Configuration Options#store_sos]]          |         |      |       |           |                                  |      |      |           |             |      |       |                                                       |            |      |       |           |             |      |       |           |
| x                  |         |      |       |           |                                  |      |      |           |             |      |       |                                                       |            |      |       |           |             |      |       |           |
</details>

### Transports
<details><summary>Table of Transports</summary>

| Plugin | cle7/xc |      |       | cle6/xc |      |       | toss3/tlcc2 |      |       | toss3/cts1 |      |       | toss3/cts1+ |      |       |
|:------:|:-------:|:----:|:-----:|:-------:|:----:|:-----:|:-----------:|:----:|:-----:|:----------:|:----:|:-----:|:-----------:|:----:|:-----:|
|        | loads   | runs | leaks | loads   | runs | leaks | loads       | runs | leaks | loads      | runs | leaks | loads       | runs | leaks |
| sock   |         |      |       |         |      |       |             |      |       |            |      |       |             |      |       |
| fabric | n/a     | n/a  | n/a   | n/a     | n/a  | n/a   |             |      |       |            |      |       |             |      |       |
| rdma   | n/a     | n/a  | n/a   | n/a     | n/a  | n/a   |             |      |       |            |      |       |             |      |       |
| ugni   |         |      |       | n/a     |      |       |             |      |       | n/a        | n/a  | n/a   | n/a         | n/a  | n/a   |
</details>

### Authentications
<details><summary>Table of Authentications</summary>

| sampler                                 | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform |
|-----------------------------------------|------------|--------------------|--------------------|-----------------------------------------------|-----------|------------------|----------|
| Ideal Case                              | P          | y                  | y                  | n                                             | *         | y                | L        |
| [[munge\| Configuration Options#munge]]  |            |                    |                    |                                               |           |                  |          |
| [[naive\| Configuration Options#naive]] |            |                    |                    |                                               |           |                  |          |
| [[none\| Configuration Options#none]]   |            |                    |                    |                                               |           |                  |          |
| [[ovis\| Configuration Options#ovis]]   |            |                    |                    |                                               |           |                  |          |

**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
</details>

## Configuration Options
A list of table(s) containing the plugin-specific options and their combinations can be found on the [[Configuration Options]] wiki page. The links provided in the sampler table above also direct you to this page. 
* New LDMSD configuration language implementation
  * **Tested by:**
### Sampler
* Sampler plugins and their option combinations
  * **Tested by:** make installcheck, SNL jenkins

### Aggregator
* Producer definitions
  * **Tested by:** 
* Updater definitions 
  * **Tested by:**
* Set instance management at producers and at aggregators
  * **Tested by:**
* Handling instance name conflicts 
  * **Tested by:**
### Storage
* Storage plugin option combinations - Please see [[Configuration Options]].
  * **Tested by:** make installcheck
* Handling and detecting schema name conflicts at store plugins
  * **Tested by:**
### Transport
* Transport plugin config options
  * **Tested by:** N/A
  * The configuration-only transports have been removed from **ldmsd v4** to
leverage the pluggable authentication capability in LDMS transport.

### Authentication
* Authentication plugin options - Please see [[Configuration Options]].
  * **Tested by:** ldms-test, make installcheck
* Interactions with the daemon startup command line
  * **Tested by:**

## Additional LDMSD Functionality
* Set arrays
  * **Tested by:** ldms-test
<details><summary>Table of Other LDMSD Configurations</summary>

| Additional LDMSD Configs                          | dev status | terminates cleanly | follows 2nd config | defaults may produce conflicting schema names | tested by | use sampler_base | platform |
|---------------------------------------------------|------------|--------------------|--------------------|-----------------------------------------------|-----------|------------------|----------|
| Ideal Case                                        | P          | y                  | y                  | n                                             | *         | y                | L        |
| [[failover\| Configuration Options#failover]]     | P          |                    |                    |                                               |           |                  | L        |
| [[setgroup\| Configuration Options#setgroup]]     | P          |                    |                    |                                               |           |                  | L        |
| [[ctl\| Configuration Options#ctl]]               | P          |                    |                    |                                               |           |                  | L        |
| [[controller\| Configuration Options#controller]] | P          |                    |                    |                                               |           |                  | L        |
| [[lsdate\| Configuration Options#lsdate]]         | P          |                    |                    |                                               |           |                  | L        |


**Table abbreviations:** 
- __Generic__: y,Y- yes, n,N- no.
- __Tested by__: MC- make check/make installcheck; LT- ldms-test.
- __Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
- __Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
- __Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, S- SLURM, T-ARM ThunderX2.
</details>

## Application Stream 
* Application stream data processing
  * **Tested by:**
* Ingesting stream data to SOS store
  * **Tested by:**

## Logging
* Readability and utility of ldmsd error messages intended for admins/users
  * Reviewed by:
* Logging daemon events and interactions with log rotation methods
  * **Tested by:**

## Build and Install
<details><summary>Plugin Build & Install Options</summary>

### Configuration Options

* Below is the table containing the configuration options across various platforms for OVIS Build & Install (via Jenkins). More information about the specific enabled/disabled plugin options for each category can be found in the existing [Gitlab test script repository (for Jenkins)](https://gitlab-ex.sandia.gov/baallan/ovis-jenkins/-/tree/master/public/sandia)

| Configure Options              | .\/autotool | .\/$base\/configure | make -j distcheck | make -j && make -j install | make -j && make -j install && make check && make installcheck | (enable all plugins) make -j && make -j install && make -j check && make -j installcheck | ./firerpms |
|--------------------------------|-------------|---------------------|-------------------|----------------------------|---------------------------------------------------------------|------------------------------------------------------------------------------------------|------------|
| **OS Agnostic Configurations** | x           | x                   | x                 |                            | x                                                             | x                                                                                        | x          |
| minimum                        |             |                     |                   |                            |                                                               |                                                                                          |            |
| noauth                         |             |                     |                   |                            |                                                               |                                                                                          |            |
| **TOSS Configurations**        | x           | x                   | x                 |                            | x                                                             | x                                                                                        | x          |
| ib                             |             |                     |                   |                            |                                                               |                                                                                          |            |
| opa                            |             |                     |                   |                            |                                                               |                                                                                          |            |
| genders                        |             |                     |                   |                            |                                                               |                                                                                          |            |
| atasmart                       |             |                     |                   |                            |                                                               |                                                                                          |            |
| rapl                           |             |                     |                   |                            |                                                               |                                                                                          |            |
| toss-snl                       |             |                     |                   |                            |                                                               |                                                                                          |            |
| toss-max                       |             |                     |                   |                            |                                                               |                                                                                          |            |
| maximum                        |             |                     |                   |                            |                                                               |                                                                                          |            |
| **Cray Configurations**        | x           | x                   | x                 |                            | x                                                             | x                                                                                        | x          |
| xc-genders                     |             |                     |                   |                            |                                                               |                                                                                          |            |
| xc-normal                      |             |                     |                   |                            |                                                               |                                                                                          |            |
| xc-max                         |             |                     |                   |                            |                                                               |                                                                                          |            |

| Plugin Enable/Disable                                                                        | Default Enabled/Disabled (E/D) | --enable or --with  | --disable            | Error Description  |
|---------------------------------------------------------------------------------------------------|--------------------------------|---------------------|----------------------|--------------------|
| **TOP LEVEL OPTIONS**                                                                           | x                              | x                   | x                    | x                  |
| --enable\|disable-rpath                                                                           | D                              | N/A - do not enable |                      |                    |
| --enable\|disable-ldms                                                                            | E                              |                     | N/A - do not disable |                    |
| --enable\|disable-sos                                                                             | D                              |                     |                      |                    |
| --enable\|disable-ocm                                                                             | D                              | N/A - do not enable |                      |                    |
| --enable\|disable-baler                                                                           | D                              | N/A - do not enable |                      |                    |
| --enable\|disable-me                                                                              | D                              | N/A - do not enable |                      |                    |
| --enable\|disable-komondor                                                                        | D                              | N/A - do not enable |                      |                    |
| ** OVIS_LIB LEVEL OPTIONS **                                                                      |   x                             |   x                  |x                      |  x                  |
| --enable\|disable-auth                                                                            | E                              |                     |                      |                    |
| --enable\|disable-sock                                                                            | E                              |                     |                      |                    |
| --enable\|disable-rdma                                                                            | D                              |                     |                      |                    |
| --enable\|disable-ugni                                                                            | D                              |                     |                      |                    |
| **LDMS LEVEL OPTIONS**                                                                            | x                              | x                   | x                    | x                  |
| --enable\|disable-ovis_auth                                                                       | E                              |                     |                      |                    |
| --enable\|disable-python                                                                          | E - if python and cython exist |                     |                      |                    |
| --enable\|disable-readline                                                                        | D                              |                     |                      |                    |
| --with-libevent \[=path\]                                                                         | N/A                            |                     |                      |                    |
| --with-libevent                                                                                   | N/A                            |                     |                      |                    |
| **Generic Sampler Options**                                                                       | x                              | x                   | x                    | x                  |
| --enable\|disable-meminfo                                                                         | E                              |                     |                      |                    |
| --enable\|disable-procinterrupts                                                                  | E                              |                     |                      |                    |
| --enable\|disable-procnfs                                                                         | E                              |                     |                      |                    |
| --enable\|disable-procnetdev                                                                      | E                              |                     |                      |                    |
| --enable\|disable-vmstat                                                                          | E                              |                     |                      |                    |
| --enable\|disable-lustre                                                                          | E                              |                     |                      |                    |
| **Cray-specific Sampler Options**                                                                 |                                |                     |                      |                    |
| --enable\|disable-kgnilnd                                                                         | D                              |                     |                      |                    |
| --enable\|disable-cray_system_sampler                                                             | D                              |                     |                      |                    |
| --enable\|disable-cray_system_sampler (--enable-gemini-gpcdr)                                     | D                              |                     |                      |                    |
| --enable\|disable-cray_system_sampler(--enable\|disable-aries-gpcdr)                              | D                              |                     |                      |                    |
| --enable\|disable-cray_system_sampler (--enable-gemini-gpcdr;--enable\|disable-aries-gpcdr)       |                                |                     |                      |                    |
| --enable\|disable-cray-nvidia OR --with-cray-nvidia-inc [=path] (only with cray_gemini_r_sampler) | D                              |                     |                      |                    |
| --with-rca \[=path\]                                                                              | N/A                            |                     |                      |                    |
| --with-rca                                                                                        | N/A                            |                     |                      |                    |
| --with-krca \[=path\]                                                                             | N/A                            |                     |                      |                    |
| --with-cray-hss-devel \[=path\]                                                                   | N/A                            |                     |                      |                    |
| --with-cray-hss-devel                                                                             | N/A                            |                     |                      |                    |
| --enable\|disable-aries-mmr (--with-aries-libgpcd LIBDIR, INCDIR)                                 | D                              |                     |                      |                    |
| **STORE OPTIONS**                                                                                 | x                              | x                   | x                    | x                  |
| --enable\|disable-csv                                                                             | E                              |                     |                      |                    |
| --enable\|disable-sos                                                                             | D                              |                     |                      |                    |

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

# Testing Methods and Infrastructure
## GitHub
### Pull Request Actions
### Push Request Actions
## Jenkins
## Test Script Repositories
## System Verification Testing

# LDMS Visualization
## Grafana
