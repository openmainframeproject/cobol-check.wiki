[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->

Gradle installation guides for various *nix platorms: 

- [General installation instructions](https://gradle.org/install/)
- [Fedora Linux 30/31/32](https://tecadmin.net/install-gradle-fedora/)
- [Fedora Linux _via_ the Snap Store](https://snapcraft.io/install/gradle/fedora)
- FreeBSD _via_ SDKMAN! 
  - Do not use pkg. It installs openjdk8 along with gradle. Use SDKMAN! instead. 
  ```shell 
    bash
    curl -s "https://get.sdkman.io" | bash 
    pkg install gradle-6.7.1
  ```
  - Update February 7, 2021: Gradle does not appear to be working on FreeBSD at this time. We recommend you use a different develoment setup.
- [OpenBSD packages](https://www.openbsd.org/faq/faq15.html#PkgFind)
- [Ubuntu Linux 20.04](https://linuxize.com/post/how-to-install-gradle-on-ubuntu-20-04/)
- [Ubuntu Linux 18.04](https://linuxize.com/post/how-to-install-gradle-on-ubuntu-18-04/)
- Gradle installation _via_ SDKMAN! 
  ```shell 
    sdk install gradle x.x.x 
  ```

