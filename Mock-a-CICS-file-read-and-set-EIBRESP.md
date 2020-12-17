[[Home]] -> [[User Guide]] -> [[Common Testing Scenarios]] ->

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ INTO WS-RECORD
            MOVE NOTFND TO EIBRESP
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT EIBRESP TO BE NOTFND
```