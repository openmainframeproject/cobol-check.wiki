## Exceptions possible in the field

#### CobolSourceCouldNotBeReadException 

The Generator caught an IOException trying to read the Cobol source file while merging a test suite with the source file.

#### ConfigFileNotFoundException 

The Config class was unable to locate the config.properties file. By default it is src/main/resources/config.properties. There is also a src/test/resources/config.properties.

#### EmptyTestSuiteException 

The Generator found the test suite passed into runSuite() contained no data. When there is no test suite, the Generator.runSuite() method should not be invoked at all. 

#### ExpectedConfigSettingNotFoundException

The config file does not contain an entry that is necessary for correct functioning of the application. The exception will have a message that identifies the path to the config file and the key value it's looking for (message INT002).

#### IOExceptionProcessingConfigFile 

The Config class caught an IOException while trying to load configuration settings from config.properties.

## Exceptions that should not be seen in the field

The exceptions and messages documented in this section are not supposed to be seen by users. They indicate an internal logic error in the application code. They are intended to help with debugging and to provide early warning during testing that we have "broken" something, and assistance with tracking down the cause. 

#### NullSourceLinePassedToTokenExtractorException 

Callers should not pass a null reference to a TokenExtractor instance. The caller needs to handle this situation.

#### PossibleInternalLogicErrorException 

The application is in an illogical state for some reason. Usually, code has detected a null reference via an if statement or a catch block in a place where null references are not supposed to occur. The accompanying message will provide additional information to narrow down the place in the code where the error was detected.

## Messages

These messages may be attached to an exception or written to a log.

#### ERR001: _variableName_ is null on entry to _classname_._methodName_() method.

This accompanies PossibleInternalLogicErrorException when the cause is a null reference that should not occur at that point in the application. Typical cause is a caller does not ensure a reference is non-null before making a call. This can happen inadvertently when we modify the code. 

#### ERR002: _configFilePath_ does not contain an entry for _configKeyValue_. 

This means a configuration setting that is necessary for the application is missing. You need to add an entry (or entries) in _configFilePath_ with the key or keys given in _configKeyValue_. The problem can also occur when you're pointing to the wrong config file, and the one you're using doesn't have that entry.

#### INF001: Attempting to load config from _configFilePath_.

Class Config method load() logs this message at the _info_ level just before it tries to load the configuration data. 

#### INF002: Config loaded successfully from _configFilePath_. 

Class Config method load() logs this message on completion of loading and computing the configuration settings.

#### INF003: TestSuite is empty on entry to Generator.mergeTestSuite() method; nothing to do here.

This means the Generator class, method mergeTestSuite(), received a TestSuite object but it had no content. There are no test cases to merge with the Cobol program under test. The tool returns the output object unmodified and terminates. This is logged at the _info_ level from Generator.mergeTestSuite().
