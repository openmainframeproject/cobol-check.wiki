[[Home]] -> [[Developer Guide]] -> 

This document was last updated on February 13, 2021.

Most open source projects do not include advice to developers about their choice of tools. For people joining the team in early 2021, it may be helpful to offer some advice, as you almost certainly fall into one of the following groups: 

* proficient in Java and new to Cobol 
* proficient in Cobol and new to Java 

Besides that, this is an open source project. That means it is nobody's full-time job. You will spend only a little time working on Cobol Check compared to the other work you do. With that in mind, it might be helpful to set up a development stack that is similar to what you normally use. 

If you are a Java programmer who will not be working much with Cobol except to write test data (Cobol source programs are "test data" for Cobol Check), you may be most comfortable using the same tools as you use for your regular work. IntelliJ IDEA, Eclipse, VSCode, and Vim/NeoVim all work fine for this project. 

If you are a Cobol programmer who will work in Java only when you are contributing to Cobol Check, you may be most comfortable using the same tools as you use for your Cobol work. 

In that case, if you use a commercial developer stack for Cobol at work, you can use the same stack for Cobol Check work. The commercial developer stacks from IBM, CA, Compuware, and Micro Focus are all based on the Eclipse IDE. If you set up your Cobol Check environment with Eclipse, you will already be familiar with the menu layout, keyboard shortcuts, configuration settings, and general behavior of your everyday work environment.

If you normally use the most popular open source stack for Cobol work, comprising VSCode with the IBM Z Open Editor and Zowe extensions, you can use the same stack for Cobol Check work. Add the Java Extension Pack, Gradle Extension Pack, and (if necessary) the Git Extension Pack to your VSCode setup. 

Some of these tools will not work with JDK 8, which is the Java level supported on zSeries systems. In that case, set up your environment with JDK 11 and use IDE settings to limit the compatibility level to Java 1.8. 

If you're a programmer who prefers a configurable text editor over an IDE, you can use Vim or NeoVim with several plugins that make the editor usable for Java programming. See the installation guides for NeoVim for details. 
