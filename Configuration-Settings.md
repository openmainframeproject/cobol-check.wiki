By default, configuration settings are in a file named config.properties located in the project root directory. The path and filename can be given as command-line arguments to the main class. See usage documentation for details. (link TBD)

## Keys and values 

#### config.loaded = production | test

This is for the tool to check itself to see if it has been initialized as expected. Generally you should leave the setting alone. 

#### resources.directory = (no default)

The relative path on the project classpath (during development) where resource files are located. Typically a value such as src/main/resources.

#### copybook.directory = copybooks 

The relative path starting from resources.directory where the Cobol copybooks to be inserted into test programs are located. These are the Working-Storage and Procedure Division copybooks injected into the copy of the program under test to support paragraph-level microtest cases.

#### locale.language, locale.country, locale.variant = (commented out by default)

You can set these to cause the tool to use a different default Locale than the system default, if desired. You can set all three, or language and country, or just language. When omitted, the tool uses the system default Locale for localizing messages on exceptions and log entries.

#### test.cobol.sources 

The path to the test Cobol files relative to the project root. This is not used in production. Note this is the path to test files used in testing the tool itself, not for testing Cobol programs _using_ the tool. 

Example: 

If the project root is "/home/username/projects/cobol-check" and the test Cobol sources are located in directory "/home/username/projects/cobol-check/src/test/resources/com/neopragma/cobolcheck/testcobolsources", then the entry will be:

test.cobol.sources = src/test/resources/neopragma/cobol/cobolcheck/testcobolsources

## "Computed" properties 

These are not set manually in the properties file. They are computed when the Config class loads the property values at runtime.

#### copybook.path = File(path-to-copybooks) 

This is a time-saver for the Generator class to read copybooks to inject into the program under test. It is based on the values of resources.directory and copybook.directory.

#### default.locale = Locale(...) 

If you specify values for locale.language, locale.country, and/or locale.variant, the Config class creates a Locale object and stores it in the runtime configuration for convenience. 






