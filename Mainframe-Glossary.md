[[Home]] -> [[Development Guide]]

This glossary for Unix/Linux/Windows/Mac users who have little or no previous experience with mainframe systems. The definitions attempt to illustrate mainframe concepts in terms familiar to that audience. Here is IBM's glossary of terms, not necessarily tailored for this audience: [IBM: Glossary of z/OS Terms and Abbreviations](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zglossary/zglossary.html).

For general or technical explanations of these topics, please refer to the documentation at the [IBM Knowledge Center](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zmainframe/toc.htm).

### - A - 

**abend** - "abnormal end". A program terminates abnormally, for instance due to an exception. Reference: [IBM: Overview of an abend](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zproblem/abovr.htm).

**access method** - Mainframes do not have _filesystems_ in the same sense as Unix, Linux, OS X, and Microsoft Windows. Instead, a variety of protocols, or _access methods_, have been developed for managing persistent data. Some of these are simple while others are sophisticated data storage and retrieval systems. On most computer systems, any single external storage device must be _formatted_ for a specific filesystem, such as NTFS, ext4, APFS, or ZFS. External storage devices for mainframes are not preformatted for a single filesystem, but can store data that is managed by different access methods. Reference: [IBM: What are access methods?](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zconcepts/zconcepts_150.htm)

### - B - 

**BSAM** - Basic Sequential Access Method. An access method that supports sequential datasets. This is an older access method that has been superceded by QSAM.

### - C - 

**compilation unit** - A set of program sources that are compiled together.

### - D - 

**dataset** - _file_. Mainframe datasets have specific formats that are managed by particular _access methods_. Reference: [IBM: z/OS Storage Constructs](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zconcepts/zconc_zosstorfilesds.htm).
 
### - R - 

**run unit** - A set of object-code artifacts that are executed together.

