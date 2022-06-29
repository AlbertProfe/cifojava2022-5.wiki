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
 
 - Spring official documentation: 
   - Project security: [Securing a Web Application](https://spring.io/guides/gs/securing-web/)
   - Architecture (_advanced_): [Spring Security Architecture](https://spring.io/guides/topicals/spring-security-architecture/) 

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
  - **Datasource H2 in memory**: `spring.datasource.url=jdbc:h2:mem:testdb`
 - Let's encrypt password: [bcrypt](https://bcrypt-generator.com/)
   - Passswords: 1234 but **biaggio/hello_biaggio**
   - [Data.sql](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/resources/data.sql) in `resources` 

              INSERT INTO CUSTOMER (ID, FIRSTNAME, LASTNAME, USERNAME, PASSWORD) VALUES (1, 'Toni', 'Montana', 'toni', $2a$12$p7soZI3kAFcxv7QFRFzNP.gjmhHrpDACSJpoTmJQnFFWD6u7IeXNe');
              INSERT INTO CUSTOMER (ID, FIRSTNAME, LASTNAME, USERNAME, PASSWORD) VALUES (2, 'Jona', 'Sales', 'joan', '$2a$12$jYdymbsZnCLPKuC2NrZGEO1PZyRVmpmoaBndyn.b.TR2z40686E7.');
              INSERT INTO CUSTOMER (ID, FIRSTNAME, LASTNAME, USERNAME, PASSWORD) VALUES (3, 'Biaggio', 'Pitter', 'biaggio', '$2a$12$y3Hc5Mn11BCt9EwMeocF3eS2VTh.anw5C3ZP8D7zTWPZyC/BAOt8e');

  - `resources/templates`:
    - [hello.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/hello.html)
    - [home.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/home.html)   
    - [login.html](https://github.com/AlbertProfe/cifojava2022-5/blob/main/library11/src/main/resources/templates/login.html) 
  - Java Configuration classes:
    - [CustomerUserDetailService.java ](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/CustomerUserDetailService.java) 
    - [MvcConfig.java](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/MvcConfig.java) 
    - [WebSecurityConfig.java](https://github.com/AlbertProfe/cifojava2022-5/blob/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11/src/main/java/io/company/securityDemo/WebSecurityConfig.java)
  - Customizing Authentication Managers:

                 @Configuration
                         public class ApplicationSecurity extends WebSecurityConfigurerAdapter {

                         @Autowired
                         DataSource dataSource;

                         ... // web stuff here

                         @Override
                         public void configure(AuthenticationManagerBuilder builder) {
                             builder.jdbcAuthentication().dataSource(dataSource).withUser("dave")
                             .password("secret").roles("USER");
                     }

                  }  
 - **How Spring Security works?** It is a _single physical Filter_ but delegates processing to a **chain of internal filters**

     - Spring Security is a single filter, but, inside of it, there are additional filters, each playing a special role
![SpringSecurity](https://raw.githubusercontent.com/spring-guides/top-spring-security-architecture/main/images/security-filters.png)
     - The following picture shows the dispatch happening based on matching the request path (/foo/** matches before /**). This is very common but not the only way to match a request. The most important feature of this dispatch process is that only one chain ever handles a request.
![security-filter](https://raw.githubusercontent.com/spring-guides/top-spring-security-architecture/main/images/security-filters-dispatch.png) 


## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/5940cdc40f9f0d94f8089f37f972ee2fd769a7f6/library11) : very basic project 
   - Project folder-tree:

![folder-tree]( https://drive.google.com/uc?id=1hN45hQfhRlXT2DM4EU1XsgxtShB9j9-8)
   - Project execution:
 
![folder-tree]( https://drive.google.com/uc?id=1XPMp5aSmECOs8KqWy41jinlmiXPnd3ZR)


