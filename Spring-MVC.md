* One of the most popular Java Web Enterprise Software Development Framework.
* Integrates very well with 3rd party libraries
* Uses DI for object relations

###Model 
Closer to data or database.

###View
Presentation Layer & mostly deals with content presentation on html,jsp pages 

###Controller
Intelligent part of the system, connects model to views.

Spring MVC is web development framework which used DI & have MVC Architecture.

##Components
###DispatcherServlet
* This is a class provided by Spring Framework. ( spring-webmvc jar)
* This routes HTTP REQUEST to right controller.
* Controller sends back data ( fetching from models ) along with view name.
* DS finds right view template from view name.
* DS merges model data to view file & sends the resultant HTML to user

###Controller
* There can be many controllers
* Controllers interact with databases & model layer
* Sends view name & model information to Dispatcher Servlet

* Provided by Spring MVC framework

###Notes on Tomcat
* Tomcat uses web.xml for configuration of web server
* In web.xml, we mention -'how to create dispatcher servlet'
* We can create multiple dispatcher servlets as well by providing different names & mappings
* web.xml will have dispatcherservlet configuration file

##Configuration
* Add dependencies in pom.xml
`  <dependency>`
    `<groupId>org.springframework</groupId>`
    `<artifactId>spring-webmvc</artifactId>`
    `<version>4.3.2.RELEASE</version>`
  `</dependency> `
* Need to have DispatcherServlet Configuration file
   - Controller Package Information
   - InternalViewResolver Object which does mapping between view name & view template
   - Configuration of static resources path & mapping
   - Bean to support file uploads
   - Settings to support file uploads
   - How Spring MVC is configured - Annotation or XML
* Controller 
   - The DS sends Http Req to all the controllers mentioned in it's configuration
   - Among all the controllers, one is chosen based on @RequestMapping information 
   - In the controller, on finding the right match - the function provides view name & model information
   - Return ModelAndView Object - consist of model information & view name
   - Controller returns ModelAndView object to DispatcherServlet
   - DS retrieves view names & uses InternalViewResolver to find view template location.
   
##Annotations
* RequestMapping
* RequestParam 