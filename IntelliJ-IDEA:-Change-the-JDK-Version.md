[[Home]] -> [[Developer Guide]] -> 

If you are using JetBrains IntelliJ IDEA to work on Cobol Check, when the project changes from one version of Java to another you must set the new Java version in the following places in IntelliJ IDEA: 

1. Preferences -> Build, Execution, Deployment -> Build Tools -> Gradle -> Gradle JVM
2. Project Structure -> Project Settings -> Project -> cobol-check -> Project SDK
3. Project Structure -> Project Settings -> Modules -> cobol-check -> Module SDK
4. Project Structure -> Project Settings -> Modules -> cobol-check -> main -> Module SDK 
5. Project Structure -> Project Settings -> Modules -> cobol-check -> test -> Module SDK 

