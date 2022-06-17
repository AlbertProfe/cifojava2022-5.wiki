Welcome to the cifojava2022-5 wiki!

# Axios CommonJS SPA Web Spring Boot Project

## Base project

- Base project:
  - @Entity `book` from `Library5`
  - POM
  - ThymeLeaf dependency
  - Library5
  - DataBase H2: `Library10`
    -  [First-time CREATE DDL](https://drive.google.com/file/d/1G5kxJpUKaL1lHpwez_w8_nCIqF68WVLx/view) : First-time CREATE DDL option (after that `UPDATE`) in `application.properties`
  - Application.properties
  - @Service, @CrudRepository JPA 2.0, @Component
  - @Test JUnit Jupiter 

- To work from base-project
  - Axios: CommonJS usage, to fetch `sync` data from **API REST endpoint** in this exercise, but later on we will work on `async`
  - SPA : **Single-page application**, readings:
    - [What is a Single Page Application?](https://huspi.com/blog-open/definitive-guide-to-spa-why-do-we-need-single-page-applications/)  
    - [Single-page application vs. multiple-page application](https://medium.com/@NeotericEU/single-page-application-vs-multiple-page-application-2591588efe58)
  
## New tools

  - Axios : [Axios is a promise-based HTTP Client for node.js and the browser.](https://axios-http.com/docs/intro)
    - Dependencies:
      - Using jsDelivr CDN: `<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>`
      - Using unpkg CDN: `<script src="https://unpkg.com/axios/dist/axios.min.js"></script>`
  - SPA : We should diffrenciate **SPA** (single page application) from **Multi-Page Applications** (MPA). 
    - [An SPA ](https://developer.mozilla.org/en-US/docs/Glossary/SPA) **(Single-page application)** is a web app implementation **that loads only a single web document, and then updates the body content of that single document via JavaScript APIs** such as [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)
    - and [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) when different content is to be shown.

   

    

## Versions

- [version 1.0](https://github.com/AlbertProfe/cifojava2022-5/tree/5f9f34909c26c6b5c5b4866ee59c3a450a3d9895/library10) : very basic project from `library5` with `axios.get`, then **parse** them into `string` and send to HTML view
  - FETCH books to load TABLE: `axios.get`

        const fetchBooks = () => {
            axios.get('http://localhost:8080/api/getBooks')
                .then(response => {
                //const books = response;
                 const books = response.data;
                 console.log(`GET all books list`, books);
                 bookListInner.innerHTML = JSON.stringify(books);
             })
            .catch(error => console.error(error));
         };

- [version 2.0](https://github.com/AlbertProfe/cifojava2022-5/tree/6e10e1ff62cba01670284181a891a37cb5e4c16b/library10) : evolving project with `fetchBooksAndPrintTable` (create Table at JS)
  - [Images create table from JS](https://drive.google.com/drive/folders/1fu5z_eaElGVX9vOalBkbjtyqmT0VPd3n?usp=sharing) 

- [version 3.0](https://github.com/AlbertProfe/cifojava2022-5/tree/065cee5396019efcd40dc8cbc80755c4951087cb/library10) : evolving project with `axios.post` and toggle show/hide FORM

   - The mechanics will be the follow;
     - After loading books at table (`axios.get`), the **toggle button** will show the `create New Book form`.
     - Fill in the form and then `submit` will call `axios.post`
     - Previosuly to `axios.post`, `sendToController` js will create the JSON-object Book.
     - After that (once the **back-end** saved the book at BD-H2) the table will be updated and the form hidden **without leave out the URL**.   

      ![Axios.post](https://drive.google.com/uc?id=18BelVpuIq_hCFWNFH1C8S_UCmPNznDKp)

- [version 4.0](https://github.com/AlbertProfe/cifojava2022-5/tree/8c8120efb38b132abb35104f9753d91ed383848b) : evolving project with all:
   - the **to-do**s (`delete` and `update`)
     - JS axios done, it is need to do the HTML job and some little work in js 
   - and a better version for `table`

     ![Axios.post and better table](https://drive.google.com/uc?id=1D22Qve6cqHsFBxRlawwJ3typnWy_53GN)