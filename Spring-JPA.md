Get Starter Link - https://spring.io/guides/gs/accessing-data-jpa/

import org.springframework.data.repository.CrudRepository;

Extend this to have Curd operations available 
`public interface CustomerRepository extends CrudRepository<Customer, Long> {`
    `List<Customer> findByLastName(String lastName);`
`}`
Customer is Data that will be persisted, Long will be the type of ID 
