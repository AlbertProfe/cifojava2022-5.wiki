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
  - RestTemplate [class](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) :** Synchronous client to perform HTTP requests**, exposing a simple, template method API over underlying HTTP client libraries such as:
    - the JDK HttpURLConnection,
    - Apache HttpComponents,
    - ReponseEntity,
    - HttpEntity  
    - and others. 
  - [WebClient](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/reactive/function/client/WebClient.html) to replace RestTemplate : on-blocking, reactive client to perform HTTP requests, exposing a fluent, reactive API over underlying HTTP client libraries such as Reactor Netty.
  
## New tools

  - Architectrure : both Spring Boot projects, different ports: **8080/8086**


       ![Spring Boot Server-Client](https://drive.google.com/uc?id=1kvQbdG6QGsDfFh0ORqPTq2-2yHvpbQNB)

  - RestTemplate :  

            public Iterable<Book> getAllBooks() {

                ResponseEntity<List<Book>> response = restTemplate.exchange(
                   "http://localhost:8080/api/books", HttpMethod.GET,
                   null,
                   new ParameterizedTypeReference<List<Book>>() {
                    });

                List<Book> books = response.getBody();
             return books;
             }
    
    

## Versions


- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/main/library6client) : very basic project Server
- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/main/library6server) : very basic project Client

- [version 1.1]( https://github.com/AlbertProfe/cifojava2022-5/tree/d2823a35093a968f09133549c4b040477576e547/library6client) : create and update at client

