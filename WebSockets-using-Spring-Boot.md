###Message Broker
* Annotate messagebroker class with @EnableWebSocketMessageBroker
* The entity in the websocket server, that receives message from client & decides where to forward & what to do. 
* Message class - Anything & everything about message
* Two types of message broker - /topic, /queue - details below
* Configure end-point, for anybody to reach the server use this end-point

Things done by Messagebroker
* Create Tunnel End Point ( Any client that wants to connect to server uses this end-point to connect )
* Configure the message broker - topic or queue
* Configure destination prefix

###Controller
MessageBroker sends request to controller functions after consuming the prefix.

###Configuration 
* Annotated with @Configuration & @EnableWebSocketMessageBroker
* @EnableWebSocketMessageBroker - This class will provide message broker configuration
* Configure MessageBroker. there are two types of message broker 
   - Queue - One to One, this is queue based. & the other one is one to many.
   - Topic - One to Many.
* MessageBroker needs to enable it's application name "/app". Whenever the url is "/app", it is going to this message broker.
* Configure end-point here. This the the point to which SockJS connection gets established.

##Flow
###Server Side
For WebSocket Configuration
* MessageBroker starts
  - gets configured of type queue(one to one) or topic(one to many)
  - gets associated with app name ("/app")
* Create end-point "/gs-guide-websocket" at server

For Controller
* @MessageMapping provides the url which will receive the messages.
* @SendTo sends message to the subscribed group.
* Message is send to client in JSON format

###Client Side (app.js)
* When client does a connect, use end-point started by server
* Client needs to tell the server which group it wants to subscribe
* Client sends message at "/app/hello". "/app" is consumed by messagebroker & "/hello" is consumed by controller
* Client on receiving the message parses & show the message using the registered function


###connect() at app.js
* Create a SockJS with end-point information
* Stomp Client gets created 
* Connect to websocket server
* Subscribe to a group

###sendMesg() at app.js
* Convert text into json format & send to connected websocket 

 <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-websocket</artifactId>
        </dependency>

        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>webjars-locator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>sockjs-client</artifactId>
            <version>1.0.2</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>stomp-websocket</artifactId>
            <version>2.3.3</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>bootstrap</artifactId>
            <version>3.3.7</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>jquery</artifactId>
            <version>3.1.0</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
 </dependencies>