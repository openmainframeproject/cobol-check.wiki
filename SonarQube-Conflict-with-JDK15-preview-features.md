[[Home]] -> [[Developer Guide]] ->

Fixed: February 11, 2021.

#### Problem

Version 3.0 of SonarQube does not handle Java 14 Records. It gets very confused, throws NullPointerException, and issues error messages that have nothing to do with the problem. 

#### Solution

With the backport to Java 1.8 to accommodate version limitations on zSeries, this problem is moot. 

