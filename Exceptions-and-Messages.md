The exceptions and messages documented here are not supposed to be seen by users. They indicate an internal logic error in the application code. They are intended to help with debugging and to provide early warning during testing that we have "broken" something, and assistance with tracking down the cause. 

## Exceptions 

#### CobolSourceCouldNotBeReadException 

The Generator caught an IOException trying to read the Cobol source file while merging a test suite with the source file.

#### ConfigFileNotFoundException 

The Config class was unable to locate the config.properties file. By default it is src/main/resources/config.properties. There is also a src/test/resources/config.properties.

#### EmptyTestSuiteException 

The Generator found the test suite passed into runSuite() contained no data. When there is no test suite, the Generator.runSuite() method should not be invoked at all. 

#### IOExceptionProcessingConfigFile 

The Config class caught an IOException while trying to load configuration settings from config.properties.

#### NullSourceLinePassedToTokenExtractorException 

Callers should not pass a null reference to a TokenExtractor instance. The caller needs to handle this situation.

#### PossibleInternalLogicErrorException 

The application is in an illogical state for some reason. Usually, code has detected a null reference via an if statement or a catch block in a place where null references are not supposed to occur. The accompanying message will provide additional information to narrow down the place in the code where the error was detected.

## Messages

#### INT001 _variableName_ is null on entry to _classname_._methodName_() method.

