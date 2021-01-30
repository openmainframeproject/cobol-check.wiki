

Some runs of ./gradlew sonarqube result in:

Failed to check if project 'neopragma_cobol-check' is bound 

and dozens of these:

A connection to https://sonarcloud.io/ was leaked. Did you forget to close a response body? To see where this was allocated, set the OkHttpClient logger level to FINE: Logger.getLogger(OkHttpClient.class.getName()).setLevel(Level.FINE);

Cobol Check contains no HTTP calls. I assume Sonarqube is using OkHttpClient to communicate with sonarcloud.io. I have been unable to find any explanation of this error except cases when the user's application fails to close a Response stream. This application does nothing of the kind. 

There is no documentation or Google hits for the message about "failed to check" if bound, nor any explanation that I could find on Sonarqube's documentation site that mentions the word "bind" or "bound". 

Workaround for now is to remove sonarqube from the project. But we need some kind of static analysis for quality checking. 
