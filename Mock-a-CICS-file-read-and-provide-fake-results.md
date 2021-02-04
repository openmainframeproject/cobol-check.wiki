[[Home]] -> [[User Guide]] -> [[Common Test Case Patterns]] ->

**Planned for release 0.0.2**

```
    MOCK CICS DATASET 'THEFILENAME' 
        ON READ
            MOVE 'AAAAABBBBBCCCCCDDDDDEEEEE' TO WS-RECORD
    END-MOCK
    PERFORM PARAGRAPH-UNDER-TEST
    EXPECT WS-FIELD-3 TO BE 'CCCCC'
```
