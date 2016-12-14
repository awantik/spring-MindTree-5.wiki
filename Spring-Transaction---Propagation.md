##Propagation
This gives ability to developers to decide, how a business method should be encapsulated in logical & physical transaction. Methods from different spring beans can be executed across different nested transaction or same transaction.

###REQUIRED
If there is same transaction open in current bean execution method, it will use the same one. Otherwise, it will create it's own transaction.
@Transactional(propagation=Propagation.REQUIRED)

###REQUIRES_NEW
New physical tx. is always created. The inner transaction may commit rollback independent of outer transaction.

###NESTED
###MANDATORY
###SUPPORTS