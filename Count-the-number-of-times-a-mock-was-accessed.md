[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

**Planned for release 0.0.1**

#### Example 1

```
       TESTSUITE 'Lots of important business stuff' 

       TESTCASE 'Audit file should be written exactly one time' 
           MOCK FILE AUDIT-FILE
               ON WRITE STATUS IS OK
           END-MOCK
           PERFORM IMPORTANT-BUSINESS-STUFF
           VERIFY FILE AUDIT-FILE WRITE HAPPENED ONCE
```

#### Example 2

```
       TESTSUITE 'Holiday pay calculation' 

       TESTCASE 'Holiday pay should not apply to contractors' 
           MOCK SQL TABLE EMPLOYEE.BENEFITS
               ON SELECT STATUS IS OK
           END-MOCK
           SET EMP-TYPE-CONTRACTOR TO TRUE
           PERFORM CALCULATE-HOLIDAY-PAY
           VERIFY SQL TABLE EMPLOYEE.BENEFITS SELECT NEVER HAPPENED
```