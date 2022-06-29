Welcome to the cifojava2022-5 wiki!

# Library11 : Web Spring Boot Project Thyemleaf-Security Password BCrypt

## Base project

- Base project:
  - Library5 base
  - POM 
    - ThymeLeaf dependency
  - DataBase H2: Library2
    - [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that UPDATE) in application.properties
    - Application.properties
 
    
## New tools
 
 - Let's encrypt password: [bcrypt](https://bcrypt-generator.com/)
 - [Securing a Web Application](https://spring.io/guides/gs/securing-web/)
 - POM dependency

          <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
          </dependency>
          <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
         </dependency>  
  - Datasource H2 in memory:` spring.datasource.url=jdbc:h2:mem:testdb`
  - [Data.sql](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/resources/data.sql) in `resources` 
  - `resources/templates`:
    - [hello.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/hello.html)
    - [home.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/home.html)   
    - [login.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/login.html) 
  - Java Configuration classes:
    - [CustomerUserDetailService.java ](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/CustomerUserDetailService.java) 
    - [MvcConfig.java](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/MvcConfig.java) 
    - [WebSecurityConfig.java](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/WebSecurityConfig.java) 

## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11) : very basic project 
