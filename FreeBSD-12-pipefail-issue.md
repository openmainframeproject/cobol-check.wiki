[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

Status: Fixed  
Reported: February 9, 2021  
Last checked: February 12, 2021

### Issue

Bug [224270](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=224270) pertaining to ```set -o pipefail``` affects FreeBSD 12.x. Although it is marked as "closed FIXED" the behavior persists. 

The purpose of the pipefail option is explained here: [Explain Shell: pipefail](https://explainshell.com/explain?cmd=env%20%7C%20cut%20-d%20%27%3D%27%20-f%201%20%7C%20grep.1posix%20-vE%20%27%5E%28PATH%7CSHELL%7CHOME%7CPWD%7CUSER%29%27).

The effect for purposes of Cobol Check development is that we can't build gradle from ports. We can use pkg, but the available package for gradle-6.7.1 bundles openjdk8, which will not support this project. If we install openjdk15 or Oracle JDK 15 after installing gradle-6.7.1 via pkg, then gradle does not work. That's a show-stopper for our purposes. 

### Workaround 

The temporary workaround is to drop back to FreeBSD 11.3. It's off support, and you'll have to set ```ALLOW_UNSUPPORTED_SYSTEM="true"``` in ```/etc/make.conf``` to run any port builds. Builds will continue to warn you repeatedly, with a 10-second timer on each warning, but at least it is possible to complete builds. 

### Fix 

Commit [484160a9cf236a5892c1ab8344de287d7a1472c1](https://cgit.freebsd.org/src/commit/bin/sh/jobs.c?h=releng/13.0&id=484160a9cf236a5892c1ab8344de287d7a1472c1) is meant to fix it in FreeBSD 13.0. When 13.0 is in STABLE or RELEASE status, we will try it.

Final release version of FreeBSD 12.2 fixes this.

