[[Home]] -> [[User Guide]] -> [[Unix and Linux User Guide]] ->

#### -c | --config-file _path-to-config-file_

The absolute path to the cobol-check configuration file on your development system. Defaults to ```_project-root_/config.properties```.

#### -l | --log-level _logging-level_ 

The value can be any one of the following, case insensitive:

* off
* fatal
* error
* warn
* info
* debug
* trace

Default is _info_.

#### -t | --test-suite-path 

Path to test suite(s). Can take colon-delimited list. Can take globs.

#### -h | --help 

Displays usage help and does not run the preprocessor.
