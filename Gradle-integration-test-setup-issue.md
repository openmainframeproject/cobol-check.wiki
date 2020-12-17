[[Home]] -> [[Development Guide]] -> [[Build Notes]]> ->

#### Dec 20 Gradle integration test setup issue

No success following the instructions here https://docs.gradle.org/current/userguide/java_testing.html#using_junit5 to set up an integration test task separately from the test task. The build always said no test events received. Tried various suggested found online as well as spending several hours doing trial-and-error experimentation. The result was always the same. 

Also attempted to use JUnit5 _tags_ as documented here https://howtodoinjava.com/junit5/junit-5-tag-annotation-example/ to distinguish slow tests from fast ones. The test classes with @Tag annotations resulted in no test events received. 

Attempted both approaches working on the command line and working inside IntelliJ IDEA. Results were the same. Even when the integration test module was manually configured in IntelliJ IDEA, the build behaved the same - no test cases were ever found.
