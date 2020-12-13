[[Home]] -> [[Development Guide]]

This glossary for Unix/Linux/Windows/Mac users who have little or no previous experience with mainframe systems. The definitions attempt to illustrate mainframe concepts in terms familiar to that audience. Here is IBM's glossary of terms, not necessarily tailored for this audience: [IBM: Glossary of z/OS Terms and Abbreviations](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zglossary/zglossary.html).

For general or technical explanations of these topics, please refer to the documentation at the [IBM Knowledge Center](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zmainframe/toc.htm).

### - A - 

**abend** - "abnormal end". A program terminates abnormally, for instance due to an exception. Reference: [IBM: Overview of an abend](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zproblem/abovr.htm).

**access method** - Mainframes do not have _filesystems_ in the same sense as Unix, Linux, OS X, and Microsoft Windows. Instead, a variety of protocols, known as _access methods_, have been developed for managing persistent data. Some of these are simple while others are sophisticated data storage and retrieval systems. On most computer systems, any single external storage device must be _formatted_ for a specific filesystem, such as NTFS, ext4, APFS, or ZFS. External storage devices for mainframes are not preformatted for a single filesystem, but can store data that is managed by different access methods. Reference: [IBM: What are access methods?](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zconcepts/zconcepts_150.htm)

### - B - 

**binder** - A program that takes output from a compiler or assembler (object code) and _binds_ it with static library modules and subprograms to make it executable. Reference: [IBM: z/OS MVS Program Management: User Guide and Reference](https://www.ibm.com/support/knowledgecenter/en/SSLTBW_2.1.0/com.ibm.zos.v2r1.ieab100/toc.htm)

**BSAM** - Basic Sequential Access Method. An access method that supports sequential datasets. This is an older access method, but you may encounter it in legacy applications.

### - C - 

**compilation unit** - A set of program sources that are compiled together.

### - D - 

**dataset** - _file_. Mainframe datasets have specific formats that are managed by particular _access methods_. Reference: [IBM: z/OS Storage Constructs](https://www.ibm.com/support/knowledgecenter/zosbasics/com.ibm.zos.zconcepts/zconc_zosstorfilesds.htm).

### - L - 

**language environment** - (LE) the facility of zOS MVS that enables programs compiled by different language compilers and different versions of the same language compiler to be executed together, calling and passing arguments and return values without any special requirements to support the different languages in play. Reference: [IBM: Language Environment](https://www.ibm.com/support/knowledgecenter/en/SSLTBW_2.1.0/com.ibm.zos.v2r1.e0za100/e0za10025.htm).

**linkage editor** - The old name for the _binder_. 

**load library** - A type of PDS (Partitioned Dataset) that manages _load modules_.

**load module** - _Casual defintion:_ An executable produced by assembly/compilation and linkage-editing (as opposed to an executable script). 

> _More-precise definition:_ An executable generally produced as output from the _binder_ (formerly known as the _linkage editor_) in a form suitable for the OS to _load_ into memory for execution. What distinguishes a _load module_ from more-modern executable formats is the fact it must be stored in a PDS (Partitioned Dataset), and some of the information necessary for execution is stored in the PDS rather than in the executable itself. 

### - P - 

**PDS** - Partitioned Dataset. A file type on zOS that functions like a library. Reference: [IBM: Structure of a PDS](https://www.ibm.com/support/knowledgecenter/en/SSLTBW_2.1.0/com.ibm.zos.v2r1.idad400/pdsst9.htm#pdsst9).
 
### - R - 

**run unit** - A set of object-code artifacts that are executed together.

