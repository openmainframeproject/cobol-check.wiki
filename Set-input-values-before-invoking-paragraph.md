[[Home]] -> [[User Guide]] -> [[Common Testing Scenarios]] ->

```
       TESTSUITE 'Set input values before invoking paragraph' 

       TESTCASE 'Get full name of Arizona based on its USPS abbreviation' 
           MOVE 'AZ' TO WS-STATE-ABBR
           PERFORM 0100-GET-STATE-NAME
           EXPECT WS-STATE-NAME TO BE 'Arizona'

       TESTCASE 'Get full name of Kentucky based on its USPS abbreviation' 
           MOVE 'KY' TO WS-STATE-ABBR
           PERFORM 0100-GET-STATE-NAME
           EXPECT WS-STATE-NAME TO BE 'Kentucky'
```

           