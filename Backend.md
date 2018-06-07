
**Codebase found at** [**bglen/ProjectSourceWeb**](https://github.com/bglen/ProjectSourceWeb)

**_Note: We might migrate Platform specific information to that platform repository's respective wiki in the future._**

## Backend Server Stack
The Backend Server stack looks as follows:

`{mariaDB Database Management} <-> {Go REST API Server} <-> (Authenticated HTTP Requests) <-> {Platform Specific Client Session}`

All the platforms, including the mobile app versions, will access the same scalable Go Server to send authenticated requests. The setup and layout of the web server follows a Model-View-Controller style to server out html view templates, using controllers to interact with authenticated data stored as models.

## GoLang RESTful API Server for MVP Rollout

[**Click here to learn the Golang Programming Language**](https://legacy.gitbook.com/book/astaxie/build-web-application-with-golang/details)

[**Quick Start Guide to Writing Go Web Apps**](https://thewhitetulip.gitbooks.io/webapp-with-golang-anti-textbook)

The main source code file is located in the ProjectSourceWeb repository at: `/main.go`

**Here is a list of endpoint functionality for the API Server:**

* getProjects
* getProject
* createProject
* deleteProject
* getAccounts
* getAccount
* createAccount
* deleteAccount

## MariaDB Database Mangement

MariaDB is an open-source fork of MySQL that is more optimized, uses less RAM, and is more suited for a scaleable database.

[https://mariadb.org/](https://mariadb.org/)

## Seelog Logging and Configuration

Although not yet implemented, we will use [Seelog](https://github.com/cihub/seelog/wiki) to easily log events that have occurred throughout execution.

## DNS Redirect Setup:

### Research Articles:

[https://blog.narenarya.in/build-rest-api-go-mysql.html](https://blog.narenarya.in/build-rest-api-go-mysql.html)
[https://www.codementor.io/codehakase/building-a-restful-api-with-golang-a6yivzqdo](https://www.codementor.io/codehakase/building-a-restful-api-with-golang-a6yivzqdo)
[https://medium.com/@gautamprajapati/writing-a-simple-e-commerce-website-api-in-go-programming-language-9f671324b4dd](https://medium.com/@gautamprajapati/writing-a-simple-e-commerce-website-api-in-go-programming-language-9f671324b4dd)
