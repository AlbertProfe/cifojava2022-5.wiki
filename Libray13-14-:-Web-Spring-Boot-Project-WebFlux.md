Welcome to the cifojava2022-5 wiki!

# Web Spring Boot Project WebFlux

## Base project

- Base project:
  - List `books`
  - POM with dependencies:
    - ThymeLeaf dependency
    - Webflux dependency

- To work from base-project
  - Reactive Paradigm: 
  - Spring Boot [Webflux](https://hantsy.github.io/spring-reactive-sample/) : [article](https://reflectoring.io/getting-started-with-spring-webflux/) and [book](https://stratospheric.dev/)
  - Spring Data [Mongo](https://hantsy.github.io/spring-reactive-sample/data/data-mongo.html): Spring Data Mongo provides reactive variants of `MongoTemplate` and `MongoRepository`, aka `ReactiveMongoTemplate` and `ReactiveMongoRepository` which have reactive capabilities. 
  - Reactive [manifesto](https://www.reactivemanifesto.org/)  
  
## New tools
 - Reactive Paradigm: **Reactive programming** is a programming paradigm that helps to implement 
   - non-blocking,
   - asynchronous,
   - and event-driven or message-driven data processing. 
   - It models data and events as streams that it can observe and react to by processing or transforming the data. 
 - Spring Boot Webflux:
   - Spring introduced a Multi-Event Loop model to enable a reactive stack known as WebFlux. 
   - It is a fully non-blocking and annotation-based web framework built on Project Reactor which allows building reactive web applications on the HTTP layer. 

![Reactive programming](https://reflectoring.io/images/posts/spring-webflux/non-blocking_request_hu2c851098de0d54cad7e10a8d6c8b280f_85250_1049x0_resize_box_3.png)
## Versions

### library13
- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/0d96432932f120cb685915de1b9b63a8d316b724/library13) : very basic project `List` to send async objects to `TH:`


### library14
- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/28d9cf26ddbf9e3768f663fbe2fa97aa1521b2ef/library14) : very basic project with MongoDB local reactive
- [version 2.0](https://github.com/AlbertProfe/cifojava2022-5/tree/main/library14) : evolution wiht audit, configuration, builder commandlinerunner and others
