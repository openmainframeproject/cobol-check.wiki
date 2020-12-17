[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

```
       TESTSUITE 'Paragraph provides output but takes no input values' 

       TESTCASE 'Get local timezone in RFC 822 format' 
           PERFORM 0200-GET-LOCAL-TIMEZONE
           EXPECT WS-LOCAL-TIMEZONE TO BE '-0700'
```

           