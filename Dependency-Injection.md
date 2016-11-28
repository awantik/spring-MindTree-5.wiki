1. Classes cannot work without relationships with other classes.
2. So, there needs to be a mechanism to connecting classes (dependency).
3. Dependency between classes was solved by making dependency class member of dependent class.
4. By making one class member of other class, it becomes responsibility of the dependent class to take care of everything.

### Definations
1. Beans - Object of a POJO class

## Annotations
1. @Configuration - This tells spring framework about the class that is capable of providing functions to create beans 
2. @Bean - This tells spring framework about the functions capable of creating beans 
3. @Scope - This tells spring the object type - singleton or prototype

## What Spring provides ?
1. It takes the responsibility of object creation.
2. ApplicationContext - Using this interface, application can request spring framework to create objects. 
3. AnnotationConfigApplicationContext - Implementation class
4. Beans by default are singleton.@Scope can be used to make them prototype




  