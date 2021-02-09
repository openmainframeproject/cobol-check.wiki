[[Home]] -> [[Developer Guide]] -> 

#### DN 09 Feb 21

Using the Java Test Runner extension from Microsoft and the Language Support for Java extension from Red Hat, there doesn't appear to be any way to make it honor the "--enable-preview" argument when running individual unit test cases. Making entries in settings.json has no effect. I've tried a number of different settings that looked as if they might have something to do with JVM arguments. 

The build.gradle file specifies "--enable-preview" and builds driven from Gradle work fine. 

It would be convenient to be able to run individual test cases, as we can do with IntelliJ IDEA or the Eclipse IDE.

As suggested in many sources of documentations and questions/answers, I have tried the VSCode command: 

```
Java: Clean the Java language server workspace
```

It never honors "--enable-preview" when I right-click on a test file name and choose Run from the context menu.

References: 
* [VSCode Java Testing](https://code.visualstudio.com/docs/java/java-testing)
* [VSCode FAQ: How can I use VSCode with new Java versions?](https://code.visualstudio.com/docs/java/java-faq#_how-can-i-use-visual-studio-code-with-new-java-versions)
* [Java on VSCode Update April 2020](https://devblogs.microsoft.com/java/java-on-visual-studio-code-update-april-2020/)
* [VSCode Marketplace: Java Test Runner](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test)
* [VSCode Marketplace: Language Support for Java](https://marketplace.visualstudio.com/items?itemName=redhat.java)
* [VSCode Marketplace: Debugger for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug)





