[[Home]] -> [[Developer Guide]] -> [[IBM zOS Platform Guide]] ->

## Option 1: JZOS package 

For cases when the user transfers files "manually" between z/OS and their local development environment, and they are not using a developer stack that includes z/OS-hosted components to simplify file transfer and job submission, we can provide a ProcessLauncher implementation that uses the JZOS library to submit JCL to JES to run test jobs. With this option, Cobol Check runs on the z/OS system.

### Relevant documentation 

* [IBM JZOS Toolkit API Docs](https://www.ibm.com/support/knowledgecenter/SSYKE2_7.0.0/com.ibm.java.zsecurity.api.70.doc/com.ibm.jzos/index.html)
* [IBM JZOS Batch Launcher and Toolkit](https://www.ibm.com/support/knowledgecenter/en/SSYKE2_8.0.0/com.ibm.java.zsecurity.80.doc/zsecurity-component/jzos.html)
* [JZOS Sample Code on GitHub](https://github.com/zsystems/java-samples) 

## Option 2: Zowe Explorer 

For cases when the user is working on an Open Source developer stack that includes VSCode and Zowe Explorer, and the z/OS instance has back-end Zowe components installed, we can provide a ProcessLauncher implementation that runs on the developer's local environment and submits test jobs to run on the z/OS system via Zowe APIs. With this option, Cobol Check runs on the developer's off-platform system and submits the test job remotely _via_ Zowe.

### Relevant documentation 

* [Zowe Documentation: zowe -> zos-ftp -> submit -> local-file](https://docs.zowe.org/stable/web_help/docs/zowe_zos-ftp_submit_local-file.html)
* [IBM Documentation: Using IBM Z Open Editor and Zowe to launch jobs](https://ibm.github.io/zopeneditor-about/Docs/zowe_submitjcl.html)

## Future reference: Commercial tools 

If Cobol Check is integrated with commercial developer stacks, such as those from IBM, Compuware, CA, and Micro Focus, then we will need to learn how to submit test jobs via those products. This is out of scope for early releases of Cobol Check. 
