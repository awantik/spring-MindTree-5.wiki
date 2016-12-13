###Message Broker
* The entity in the websocket server, that receives message from client & decides what to do. 

* Message class - Anything & everything about message

###Controller


###Configuration 
* Annotated with @Configuration & @EnableWebSocketMessageBroker
* Configure MessageBroker. there are two types of message broker 
   - Queue - One to One, this is queue based. & the other one is one to many.
   - Topic - One to Many.
* MessageBroker needs to enable it's application name "/app". Whenever the url is "/app", it is going to this message broker.
* Configure end-point here. 

##Flow
###Server Side
For WebSocket Configuration
* MessageBroker starts
  - gets configured of type queue(one to one) or topic(one to many)
  - gets associated with app name ("/app")
* Create end-point "/gs-guide-websocket" at server

For Controller
* @MessageMapping provides the url which will respond to messages.
* @SendTo sends message to the subscribed group.
* Message is send to client in JSON format

###Client Side (app.js)
* When client does a connect, use end-point started by server
* Client needs to tell the server which group it wants to subscribe
* Client sends message at "/app/hello". "/app" is consumed by messagebroker & "/hello" is consumed by controller
* Client on receiving the message parses & show the message