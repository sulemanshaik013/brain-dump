# Spring Data JPA and Hibernate

JPA entity mapping, identity/equality, transactions, fetching, pagination, specifications and native queries.

## Entity mapping and indexes

- [Hibernate persistent classes: equals() and hashCode()](https://docs.jboss.org/hibernate/core/4.0/manual/en-US/html/persistent-classes.html#persistent-classes-equalshashcode) - identity for detached and transient instances.
- [EclipseLink `@Index` extension](https://eclipse.dev/eclipselink/documentation/2.5/jpa/extensions/a_index.htm) - declaring an index on an entity or attribute.
- [What is the difference between a model and an entity?](https://stackoverflow.com/questions/8743995/what-is-difference-between-a-model-and-an-entity)
- [Why should we use `@Enumerated`?](https://stackoverflow.com/questions/73054407/why-should-we-use-enumerated-in-jpa) - ordinal vs string storage and the risk of reordering enum constants.

## Transactions

- [`No EntityManager with actual transaction available for current thread`](https://stackoverflow.com/questions/32269192/spring-no-entitymanager-with-actual-transaction-available-for-current-thread) - repository call outside a transaction; `@Transactional` applies to external calls only.

## Fetching

- [Hibernate - more than one row with the given identifier was found](https://stackoverflow.com/questions/24210478/hibernate-more-than-one-row-with-the-given-identifier-was-found-error) - duplicate rows for one id: broken unique constraint or bad collection join.
- [`MultipleBagFetchException`: cannot simultaneously fetch multiple bags](https://stackoverflow.com/questions/32366376/caused-by-org-hibernate-loader-multiplebagfetchexception-cannot-simultaneously) - use `Set`, `@OrderColumn` or split the fetch into two queries.

## Pagination

- [Creating pagination in Spring Data JPA](https://stackoverflow.com/questions/40714707/creating-pagination-in-spring-data-jpa) - `Pageable`, `Page` vs `Slice`; see [REST API pagination](../05-API-and-Integrations/REST-API.md).

## Specifications and aggregation

- [spring-data-jpa #2361](https://github.com/spring-projects/spring-data-jpa/issues/2361) - group by with specifications.
- [Spring Data JPA Specification group by](https://stackoverflow.com/questions/36369284/spring-data-jpa-specification-groupby)
- [JPA Specifications with group by and aggregation](https://artur.rocks/jpa-specifications-with-group-by-aggregation/)

## JDBC and native queries

- [Custom queries with JdbcTemplate in Spring Boot (Twilio)](https://www.twilio.com/en-us/blog/java-custom-queries-jdbctemplate-springboot) - when JPA gets in the way of a reporting query.
