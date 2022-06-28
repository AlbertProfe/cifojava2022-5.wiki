Welcome to the cifojava2022-5 wiki!

# Websockets Spring Boot Project with JS Web-Client SockJS & Stomp

## Base project

- Base project:
  - Library7 base
  - POM with dependencies:
    - STOMP websocket
    - webjar for SockJS 
  - Intro to websocket: AWS ApiGateway with Lmabda-DynamoDB NoSQL, slack [link](https://cifojava2022.slack.com/archives/C03M96FBF4K/p1656325245026259)
    - AWS Lambda with trigger API Websokcet Gateway
      
    

- To work from base-project
  - Stomp: [Using WebSocket to build an interactive web application](https://spring.io/guides/gs/messaging-stomp-websocket/)
  - `resources/static` JS client 
  - example: 
    - [Create Spring Boot + WebSocket Application using STOMP and SockJS](https://www.dariawan.com/tutorials/spring/create-spring-boot-websocket-app-using-stomp-and-sockjs/)
    - [Spring Boot + WebSocket Basic Example](https://www.dariawan.com/tutorials/spring/spring-boot-websocket-basic-example/)
 - WebSocket general sheme

    ![WebSocket](https://drive.google.com/uc?id=1eYbctoAcoA1FRwqmHyFFvuP2kPqRtZCf )
    
## New tools
 
 - `WebSocketConfig` is annotated with `@Configuration` to indicate that it is a Spring configuration class. 
 - `@EnableWebSocketMessageBroker` enables WebSocket message handling, backed by a message broker.
 - `configureMessageBroker(`) method implements the default method in **WebSocketMessageBrokerConfigurer** to configure the message broker.
 - `registerStompEndpoints()` method registers the _/gs-guide-websocket_ endpoint, enabling SockJS fallback options so that alternate transports can be used if WebSocket is not available. 
   - The `SockJS` client will attempt to connect to _/gs-guide-websocket_ and use the best available transport (websocket, xhr-streaming, xhr-polling, and so on).

 - WebSocket vs HTTP

      ![WebSocket vs HTTP](https://drive.google.com/uc?id=1yDiCdQWSU3SyGBaxLjMh1ZIrjkR9_iwp)


## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/e3b3dc74bf7368c4228bcee4f9e706ac11a30fd1/library8) : very basic project 
