# Multi-tenancy

Serving multiple tenants from one application: routing data sources per tenant, Hibernate multi-tenant strategies and schema migration for each tenant.

## Routing data sources

- [Abstract routing data source (Baeldung)](https://www.baeldung.com/spring-abstract-routing-data-source) - `AbstractRoutingDataSource` with a `ThreadLocal` tenant key.
- [Spring Data JPA with multiple databases (Baeldung)](https://www.baeldung.com/spring-data-jpa-multiple-databases)
- [Configure and use two data sources in Spring Boot](https://stackoverflow.com/questions/30337582/spring-boot-configure-and-use-two-data-sources/30344608#30344608)
- [aws-advanced-jdbc-wrapper discussion #669](https://github.com/aws/aws-advanced-jdbc-wrapper/discussions/669) - routing/failover behaviour when proxying JDBC connections.

## Hibernate multi-tenancy

- [Integrating Hibernate's multi-tenant feature with Spring Data JPA](https://spring.io/blog/2022/07/31/how-to-integrate-hibernates-multitenant-feature-with-spring-data-jpa-in-a-spring-boot-application)
- [Setting up a `MultiTenantConnectionProvider` with Hibernate 4.2 and Spring 3.1](https://stackoverflow.com/questions/16213573/setting-up-a-multitenantconnectionprovider-using-hibernate-4-2-and-spring-3-1-1) - older versions, still the clearest explanation of the provider contract.

## Schema migration per tenant

- Example project and the multiple-data-source caveat are covered in [Liquibase](../03-Databases/Liquibase.md).
