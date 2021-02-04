[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

**Planned for release 0.0.1**

```
       TESTSUITE 'Stub a paragraph so it does nothing' 

       TESTCASE 'Invoice cannot be finalized without sales tax calculation' 
           MOCK PARAGRAPH CALCULATE-SALES-TAX END-MOCK
           PERFORM FINALIZE-INVOICE
           EXPECT INV-ERROR-CODE TO BE '13'
```