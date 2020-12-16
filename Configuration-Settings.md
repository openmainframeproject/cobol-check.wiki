[[Home]] -> [[User Guide]] -> [[General User Guide]] ->

By default, configuration settings are in a file named config.properties located in the project root directory. The path to the config file can be given as a command-line arguments to the main class. See usage documentation for details. (link TBD)

## Keys and values 

#### application.copybook.filename.suffix = none 

If the application copybook filenames have a suffix, specify it here without the period. 

Example:

```
application.copybook.filename.suffix = CBL
```

The default is _none_, and if the property is not present in the config file cobol-check will assume "none".

#### application.source.directory = path

The path to the root directory where source files for the application under test are located. In _config.properties_ this points to the user's application source. Can be an absolute path (starting with /) or a relative path starting at the project root directory. In _testconfig.properties_ it points to the Cobol sources used in cobol-check's own test suite.

Examples:

```
# relative
application.source.directory = app/copy
```

or

```
# absolute
application.source.directory = /home/myuser/projects/myapp/src/main/cobol/com/foo/bar/app/copy
```

or

```
# absolute
application.source.directory = C:\Users\myuser\Documents\myapp\src\main\cobol\com\foo\bar\app\copy
```

#### application.copybook.directory = path

The path to the root directory where copybooks for the application under test are located. In _config.properties_ this points to the user's application copybooks. Can be an absolute path (starting with /) or a relative path starting at the project root directory. In _testconfig.properties_ it points to the copybooks used in cobol-check's own test suite.

#### cobolcheck.copybook.directory = copybooks 

The relative path starting from resources.directory where the cobol-check copybooks to be inserted into test programs are located. These are the Working-Storage (ZUTZPCWS) and Procedure Division (ZUTZPCPD) copybooks injected into the copy of the program under test.

#### config.loaded = production | test

This is for the tool to check itself to see if it has been initialized as expected. In _config.properties_ this will be set to _production_. In _testconfig.properties_ it will be set to _test_. Users who create additional environments where cobol-check needs to run are free to define any value they wish for this property. 

#### copy.replacing.patterns = pattern1, pattern2...

If you want cobol-check to expand application copybooks (copybook.expansion = true) and your application uses COPY with the REPLACING option to assign prefixes to data element names, in the style of "COPY CONTACT REPLACING ==(PRFX)== BY ==CUST==.", then specify the text replacement pattern(s) found in the application code. Otherwise, cobol-check will not know how to expand copybooks that use this feature. Use "X" to represent the text to be replaced (like PRFX in the previous sentence).

Example:

```
copy.replacing.patterns = ==((X))==, ::X::
```

#### copybook.expansion = false | true

This controls whether cobol-check expands Cobol copybooks in the application under test. In some situations, it may be necessary for cobol-check to expand copybooks, as the merge of test code and production code occurs prior to compilation. See [[Copybook Expansion]] for more information.

#### resources.directory = (no default)

The relative path on the project classpath (during development) where resource files are located for cobol-check's own development and testing. Typically this will be a value such as src/main/resources or src/test/resources.

#### locale.language, locale.country, locale.variant = (commented out by default)

You can set these to cause the tool to use a different default Locale than the system default, if desired. You can set all three, or language and country, or just language. When omitted, the tool uses the system default Locale for localizing messages on exceptions and log entries.

## "Computed" property 

This not set manually in the properties file. It is computed when the Config class loads the property values at runtime.

#### default.locale = Locale(...) 

If you specify values for locale.language, locale.country, and/or locale.variant, the load() method of the Config class creates a Locale object and stores it in the runtime configuration for convenience. 






