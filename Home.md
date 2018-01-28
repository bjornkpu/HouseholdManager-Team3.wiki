# Household Manager
-----


### WIKI Content:
[Vision Document](https://drive.google.com/open?id=1eO5yBYcHTHyx6gsWCu4oJ4o1JcQ8BT6_)

1. System and demands

    * [System Demands](Backlog)
    * [Domain Model](Domain)

2. System Doc

    * [Architecture](Architecture)
    * [Classes](https://github.com/bjornkpu/HouseholdManager-Team3/raw/master/docs/diagram.png?raw=true)
    * [Database](Database)
    * [CI and Testing](Continuous-Integration-and-Testing)
    * [Security](Security)
    * [User tests](Brukertester)
    
3. Installation and user help

    * [Installation](Install)
    * [FAQ](Faq)

# System

## Arkitektur
![Team 3 Architecture](https://github.com/bjornkpu/HouseholdManager-Team3/blob/master/Arcitecture.png)

## Project Structure
```
|-- .idea                                    <- IntelliJ setup
|-- lib                                      <- External libraries
|   `-- libraries.jar
|-- SQL
|   |-- db.properties                        <- Properties for the database
|   `-- dbSetup.sql
|-- src                                      <- All the source code
|   `-- main
|       |-- java                             <- All the java code
|       |   |-- data
|       |   |   `-- objects.class
|       |   |-- db
|       |   |   `-- daos.class
|       |   |-- services
|       |   |   `-- services.class
|       |   `-- util
|       |       `-- utils.class
|       `-- webapp                           <- Everything for the webapp. HTML and JS root
|           |-- WEB-INF                      <- Webapp config
|           |   `--web.xml
|           |-- css
|           |   `-- styles.css
|           |-- images
|           |   `-- favicons.png
|           |-- index.html
|           `-- scripts.js
|-- test                                     <- JUnit tests
|   |-- data
|   |   `-- objectsTest.class
|   |-- db
|   |   `-- daosTest.class
|   `-- util
|       `-- utilsTest.class
|           `-- java
|-- docs
|   |-- images.png
|   `-- javadoc
|       `-- javadoc.html
`-- pom.xml                                  <- Project config
```
## Classes
![Class Diagram](https://github.com/bjornkpu/HouseholdManager-Team3/blob/master/docs/class_diagram.png?raw=true)
[Original picture here](https://github.com/bjornkpu/HouseholdManager-Team3/blob/master/docs/class_diagram.png?raw=true)

## REST-API
TODODODODODOODOD

## Database
![ER diagram](https://scontent-arn2-1.xx.fbcdn.net/v/t35.0-12/27393346_10155969006845930_873151064_o.jpg?oh=77fc60afee6406417ee5087bc906827c&oe=5A6ED050)
[Original picture here](https://scontent-arn2-1.xx.fbcdn.net/v/t35.0-12/27393346_10155969006845930_873151064_o.jpg?oh=77fc60afee6406417ee5087bc906827c&oe=5A6ED050)

## Javadoc
LINK HERE

## Installation
TODODODOOD

## Continuous Integration
The project uses [Travis-CI](https://travis-ci.org/) for continuous integration.  
 **Build log**: [Travis-CI Build Log](https://travis-ci.org/bjornkpu/HouseholdManager-Team3)
### Settings
```yml
language: java
sudo: false
script: mvn clean verify
notifications:
  email:
    - krisnyb@stud.ntnu.no

script: "mvn cobertura:cobertura -B"

after_success:
  - bash <(curl -s https://codecov.io/bash) -t ce6c8225-9b63-43d1-b59a-161d61f0e067
```

## Testing and Code Coverage
### Testing
This project has implemented automatic unit-testing on the methods which has the biggest impact on the overall functionality of the system. This makes it easier to catch errors and changes which interrupts with the system performance.    
  
Status of last build: [![Build Status](https://travis-ci.org/bjornkpu/HouseholdManager-Team3.svg?branch=master)](https://travis-ci.org/bjornkpu/HouseholdManager-Team3)  
  
Testing the design of application is done through user-tests. See "INSERT LINK TO USER TEST".  
  
Service class (REST) testing is handled through creating HTTP-requests using tools such as Postman and curl.
  
### Code Coverage
The project uses [codecov.io](https://codecov.io) for code coverage statistics.   
 
 
| Package      | Total Coverage | Tracked Files | Lines Hit     | Lines Partial| Line Missed|
|--------------|----------------|---------------|---------------|--------------|------------|
| src/main/java|    48.06%      |     2430      |       1168    |      172     | 1090       |
|              |                |               |               |              |            |
  
For more detailed and updated stats: [Team 3 Codecov.io](https://codecov.io/gh/bjornkpu/HouseholdManager-Team3)

## System Security
### SQL-Injection
To prevent SQL-injection, we have implemented prepared statements in our DAO classes which prevents the user from injecting malicious SQL-queries to the database.
### Cross-Site Scripting (XSS)
To prevent XSS we escape all the user inputs before it is sent to the database.These checks are usually done client-side in JavaScript, but some of the logic is also handled in the Service classes.  
 We used the [OWASP XSS Cheat Sheet](https://www.owasp.org/index.php/XSS_Filter_Evasion_Cheat_Sheet) to test injecting malicious code to the application.
### Password Encryption
To maintain expected password security, the passwords are hashed with sha256 client-side, then salted and rehashed on the server before stored in the database. 
### Sessions
To log in to the system, you will need a username and password. When logged in, the user is given a session. If a session does not exist the user will be logged out and redirected to login page from the system. The session also has a expiry date.  
##3 HTTP requests
To prevent GET,POST,PUT and DELETE requests from unauthorized users, you will need a valid session which is checked server-side upon each HTTP request.


Helpful pages for WIKI-editing in the **Markdown** format:

[Markdown user help](https://gitlab.stud.iie.ntnu.no/help/user/markdown#wiki-specific-markdown)

[Markdown Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#links)
