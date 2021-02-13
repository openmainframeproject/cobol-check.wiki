[[Home]] -> [[Developer Guide]] -> [[Unix and Linux Platform Guide]] ->  

Don't depend on the Eclipse packages available with apt or snap. They are problematic.

Visit [the Eclipse download site](https://eclipse.org) and download the Eclipse installer. Extract the distribution archive into /opt and run the installer. **Note:** The downloaded filename may differ from this example.

**Important:** The instructions on eclipse.org have you execute the installer with sudo. If you do that, Eclipse will be owned by root and you will not be able to run it as yourself. 

```shell 
cd [your download directory]
sudo tar -xf eclipse-inst-jre-linux64.tar.gz -C /opt
cd /opt/eclipse-installer 
./eclipse-inst
```

The installer prompts you to select a particular packaging of the Eclipse IDE. For working on the Cobol Check project, all you need is the Eclipse IDE for Java Developers. 

The installer finds the JDK that you have already installed and set as your default. You have an opportunity to change this before proceeding with the installation, if you wish. 

When you press "Install" the installer will ask you to agree to the user agreement. After you agree, the installer proceeds and gives you the option to launch Eclipse right away. Launch Eclipse from this installer dialog. Otherwise, some of the final installation steps might not be completed. 

When Eclipse IDE starts, it prompts you for a "workspace" directory. Select the directory where you normally keep your software projects. 

## Configure Eclipse IDE for Cobol Check 

Assuming you have already cloned the Cobol Check repository, choose "Import Projects" from the menu on the left-hand side of the Eclipse window. Eclipse will display a dialog with various options for importing projects. Cobol Check is set up to use Gradle, so expand the Gradle option and highlight "Existing Gradle Project". Now press "Next".

Eclipse displays a dialog explaining the Gradle import wizard. Do as you please regarding the option to display this each time you import a Gradle project, and press "Next". 

Browse to the Cobol Check project root directory on your system and press "Finish". 

Now the Gradle import wizard will try to apply the settings from build.gradle to the Eclipse environment. Sometimes this works well and sometimes you have to tweak a few settings inside Eclipse. 

In the Package Explorer pane of Eclipse, right-click the build.gradle file. If this is a fresh install, the only option available will be "Run configurations...". Choose that option. This opens a "Run Configurations" dialog. 

The left-most small icon in that dialog is the "New Configuration" button. This may not be intuitively obvious. Choose "New Configuration" and create a "Gradle Task" run configuration. Give it a name that means something to you, like "All Tests". 

To set the working directory, press "Workspace..." and Eclipse will default to the workspace directory you specified on startup. Your Cobol Check project root directory should be listed. Select it, and Eclipse will fill in the field correctly with an Eclipse-specific variable name that you probably could not guess on your own unless you're already pretty familiar with Eclipse.

Choose "Add" under "Gradle Tasks" and enter the name of a task from the build.gradle file. We suggest specifying "clean", and then hit "Add" again and add "test". 

Now choose "Run" to see if Eclipse has been configured properly. It will open a panel at the bottom of the Eclipse window entitled "Gradle Executions" where you can see the output of the run. This should be equivalent to running ```./gradlew clean test``` on a command line. To see the output, view the "Console" tab at the bottom of the Eclipse window. 

## Mate Desktop 

If you're using the Mate desktop, the eclipse installer will not define Eclipse as a "development" application. It will be placed in the "Other" category in the Mate menu system. If this bothers you, you can change it with a menu editor called ```alacarte```. 

Install alacarte: 

```shell 
sudo apt install alacarte
```
















