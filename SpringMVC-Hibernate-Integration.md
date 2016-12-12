Steps to Create SpringMVC Project
* Create the following package -
  1. Controller - Provides controller functionalities
  2. DAO  - Talks to hibernate
  3. Model  - Contains all models 
  4. Service - Models are class definitions, where their tables will be created in database.But, we need to provide services for the models. Possible services can be CURD operations. 

###DAO
* DAO is dependent on SessionFactory
* This is for database abstraction of an object. To map something to database, create a DAO of it. 
* Whenever, we save something in DAO. It gets saved into database.
* DAO abstracts persisting mechanism. 

###Service Classes
* Service class dependent on DAO class object.
* This contains reference to DAO so that, it can send person objects to database.
* Service class of a model provides application functionality that a model intends to provide.

###Controller Classes
* Controller dependent on Service Class object
* This is the entry point of user request.
* Controller functions gets information from models using service classes.
 