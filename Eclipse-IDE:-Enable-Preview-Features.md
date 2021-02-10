[[Home]] -> [[Developer Guide]] -> 

To enable preview features: 

1. In Eclipse, navigate to project Preferences -> Java Build Path -> 
2. Ensure the project is using JDK 15 throughout
3. Navigate to project Preferences -> Java Compiler 
4. Select "Enable project specific settings
5. De-select "Use compliance from execution environment"
6. De-select "Use '--release' option"
7. De-select "Use default compliance settings"
8. Select "Enable preview features for Java 15"
9. Choose "Apply and Close" 
10. Respond "Yes" to the prompt to rebuild the project 

Also change build configurations to specify vmArgs "--enable-preview".
