Lots more to be added here.
# LDMSD
* Generation of makefiles (./autogen.sh)
  * Tested by: github actions, SNL jenkins
* Configuration with various build option combinations
  * Tested by: github actions, SNL jenkins
* Build process
  * Tested by: github actions, SNL jenkins
* Install process
  * Tested by: github actions, SNL jenkins
* RPM package process for specific platforms and platform families
  * Tested by: SNL jenkins, SNL OBS
* Sampler plugins and their option combinations
  * Tested by: make installcheck, SNL jenkins
* Set arrays
  * Tested by: ldms-test
* Transport plugins and their option combinations
* Authentication plugins and their options
  * Tested by: ldms-test, make installcheck
* Auth plugins and interactions with the daemon startup command line
  * Tested by:
* Storage plugins and their option combinations
  * Tested by: make installcheck
* Logging daemon events and interactions with log rotation methods
  * Tested by:
* Producer definitions on aggregators
  * Tested by: 
* Updater definitions on aggregators
* Set instance management at producers and at aggregators
* Application stream data processing
* Handling instance name conflicts at aggregators
* Handling and detecting schema name conflicts at store plugins
* Readability and utility of ldmsd error messages intended for admins/users
* New LDMSD configuration language & conventions
* Ingesting stream data to SOS
* Reconfiguring operating samplers

|sampler|dev status|terminates cleanly|follows 2nd config|defaults may produce conflicting schema names|tested by|use sampler_base|platform|
|---|---|---|---|---|---|---|---|
|Ideal Case |P|y|y|n|*|y|L|
|app_sampler| | | | | | | |
|appinfo    | | | | | | | |
|aries_mmr  | | | | | | | |
|array_example| | | | | | | |
|clock      |B|y|n|n|MC|n|L|
|cray_power_sampler| | | | | | | |
|cray_system_sampler| | | | | | | |
|dstat      |P|y| | | | |L|
|filesingle |P|y| | | | |L|
|generic_sampler| | | | | | |L|
|grp_test   |B | | | | | |L|
|hello_sampler| | | | | | |L|
|ibm_occ    |P| | | | | |I|
|ibnet      |R| | | | | |M|
|_sampler_|_status_|_terminates_|_2nd_|_conflicting_|_tested_|_sampler_base_|_platform_|
|job_info   |P| | | | | |L|
|kgnilnd    |P| | | | | |C|
|jobid      |P| | | | | |L|
|edac       |P| | | | | |L|
|lnet_stats |P| | | | | |L|
|loadavg    |P| | | | | |L|
|lustre2_client|P| | | | | |L|
|llnl-lustre-*|P| | | | | |L|
|meminfo    |P|y|n|y|MC|y|L|
|msr_interlagos| | | | | | |C|
|opa2       |P| | | | | |O|
|papi_sampler| | | | | | | |
|perfevent  | | | | | | | |
|procdiskstats| | | | | | | |
|_sampler_|_status_|_terminates_|_2nd_|_conflicting_|_tested_|_sampler_base_|_platform_|
|procinterrupts| | | | | | | |
|procnetdev | | | | | | |L|
|procnfs    | | | | | | | |
|procstat   | | | | | | | |
|sampler_atasmart| | | | | | | |
|shm        | | | | | | | |
|slurm_sampler| | | | | | | |
|switchx    | | | | | | | |
|switchx_eth| | | | | | | |
|synthetic  | | | | | | | |
|sysclassib | | | | | | |M|
|syspapi    |P| | | | | |L|
|test_sampler| | | | | | |L|
|tx2mon     |P|y| | | | |T|
|variable   |B| | | | | |L|
|vmstat     |P| | | | | |L|
|_sampler_|_status_|_terminates_|_2nd_|_conflicting_|_tested_|_sampler_base_|_platform_|

Table abbreviations: 
__Generic__: y,Y- yes, n,N- no.
__Tested by__: MC- make check/make installcheck; LT- ldms-test.
__Dev status__: B- Benchmark, R- deprecated, P- production, D- in development.
__Use sampler base__: Y- strictly, M- mixin functions only, O- overrides some base behaviors.
__Platform__: L- any linux, I- IBM/Power, C- Cray, M- Mellanox, O- Omnipath, T-ARM ThunderX2.
# SOS/DSOS storage
* DSOS configuration
* DSOS scaling
* DSOS version compatibility
* DSOS query language(s)
# Maestro daemon manager
* aggregator balancing
* 