[[Home]] -> [[Developer Guide]] ->

Fixed: February 11, 2021.

#### Problem

As of the upgrade to Java 15 in February, 2021, we have commented-out Jacoco from build.gradle. There is a snapshot version 0.8.7 of Jacoco agent that supports Java 15, but the latest version in Maven Central as of this time is 0.8.6. We will reinstate code coverage as soon as a suitable version of the Jacoco agent becomes available. 

#### Solution 

With the backport to Java 1.8 to accommodate version limitations on zSeries, conflicts between Java 15 preview features and Jacoco are moot. 