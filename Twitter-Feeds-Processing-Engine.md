###Enabling service
* Create an in apps.twitter
* Get Consumer Key, Secret Key, Access Token, Access Token Secret - add in properties file
* Choose the filters you are interested in - add in properties file

###Dependencies
<dependency>
    <groupId>org.twitter4j</groupId>
    <artifactId>twitter4j-core</artifactId>
    <version>4.0.4</version>
</dependency>
<!-- https://mvnrepository.com/artifact/org.twitter4j/twitter4j-stream -->
<dependency>
    <groupId>org.twitter4j</groupId>
    <artifactId>twitter4j-stream</artifactId>
    <version>4.0.4</version>
</dependency>

###Code Flow
* Load keys,secrets & keywords from properties file
* Configure how to store the data
* Create twitter_stream
* Provide the filters you are interested in.
* Whenever there is a mesg of your interest, the listener function gets invoked.