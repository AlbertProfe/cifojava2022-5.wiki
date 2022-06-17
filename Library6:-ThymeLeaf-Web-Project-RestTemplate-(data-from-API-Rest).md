Welcome to the cifojava2022-5 wiki!

# ThymeLeaf Web Project RestTemplate (data from API Rest)

## Base project

- Base project:
  - @Entity `book` from `Library1` and `JPA-H2`: **library6server**
  - **POJO** `book` from `Library5` and `TH`: **library6client**
  - POM
  - ThymeLeaf dependency
  - DataBase H2: `Library6server`
    -  [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties`
  - Application.properties
  - @Service, @CrudRepository JPA 2.0
  - @Test JUnit Jupiter 

- To work from base-project
  - Architectrure **Server** (Spring Boot) ` <API REST>` **Client** (Spring Boot)  
  - RestTemplate [class](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) : Synchronous client to perform HTTP requests, exposing a simple, template method API over underlying HTTP client libraries such as the JDK HttpURLConnection, Apache HttpComponents, and others.
  
## New tools

  - Architectrure : both Spring Boot projects, different ports: **8080/8086**

    ![Spring Boot Server-Client](https://drive.google.com/uc?id=11kvQbdG6QGsDfFh0ORqPTq2-2yHvpbQNB)

  - RestTemplate : We should diffrenciate **SPA** (single page application) from **Multi-Page Applications** (MPA). 
    
    

## Versions


- [version 1.0]() : very basic project Server
- [version 1.0]() : very basic project Client


 
