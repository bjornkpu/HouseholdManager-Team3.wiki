# Household Manager
-----


### WIKI Content:
[Vision Document](https://drive.google.com/open?id=1eO5yBYcHTHyx6gsWCu4oJ4o1JcQ8BT6_)

1. [System and demands](#system-demands)

    * [System Demands](#user-stories--product-backlog-norwegian)
    * [Domain Model](#domain-model)

2. [System Doc](#system)

    * [Architecture](#architecture)
    * [Project Structure](#project-structure)
    * [Classes](#classes)
    * [Rest-API](#rest-api)
    * [Database](#database)
    * [JavaDoc](#javadoc)
    * [Installation](#installation)
    * [Continuous Integration](#continuous-integration)
    * [Testing and Code Coverage](#testing-and-code-coverage)
    * [System Security](#system-security)
    * [FAQ](#frequently-asked-questions)
    
3. User Tests

    * [#1](Brukertest1)
    * [#2](Brukertest2)
    * [#3](Brukertest3)
    * [#4](Brukertest4)

   

# System Demands
## User stories / Product backlog (Norwegian)
### Registrering og log-in
#### Som en bruker vil jeg kunne registrere meg til systemet vha. e-post, slik at jeg kan logge inn med mine egendefinerte kredentialer (9)
- Brukeren skal ha en bekreftelse vha. e-post at han er registrert (2)
- Brukeren aktiverer kontoen vha. denne e-posten (2)
- Brukeren må oppgi en gyldig e-post-adresse (4)
- Passordet brukeren velger skal ikke vises på skjermen (10)
- Brukeren skal bekrefte passordet han velger ved registrering (10)

#### Som en bruker vil jeg kunne logge inn på en alternativ måte, f.eks via facebook, slik at jeg ikke nødvendigvis må registrere meg på vanlig måte (1)
- Brukeren skal få all nødvendig informasjon overført fra ekstern kilde (10)
- Profil, passord og konto
- Som en bruker vil jeg kunne logge ut av systemet, slik at jeg ikke bruker båndbredde på det når jeg er ferdig å bruke systemet (10)
- Brukeren skal få informasjon om at han/hun er logget ut (8)
- Brukeren skal bli sendt tilbake til innloggingssiden ved utlogging (8)
- Brukeren skal ikke ta ressurser av siden når han/hun er logget ut (8)
- Session skal invalideres (9)

#### Som en bruker vil jeg kunne oppdatere informasjonen systemet lagrer om meg, slik at jeg fremdeles kan være tilgjengelig hvis jeg bytter kontaktinformasjon (6)
- Brukeren skal kunne bytte navn (3)
- Brukeren skal kunne bytte passord, men konfirmasjon slik som i registreringen (5)
- Brukeren skal kunne bytte email (4)
- Brukeren skal kunne bytte tlf. nummer (3)

#### Som en bruker vil jeg kunne få et nytt passord til kontoen min over e-post, slik at jeg ikke trenger å lage en ny konto hvis jeg glemmer passordet mitt(8)
- Brukeren skal kunne utnytte denne muligheten uten å logge inn (10)
- Eposten skal kunne kreve en ekstra form for sikkerhet (link til pw-skifte) (4)

#### Som en bruker vil jeg kunne slette kontoen min, slik at systemet ikke lengre lagrer personlig informasjon om meg (3)
- Systemet skal slette nødvendige koblinger ved sletting av bruker (10)
- Brukeren kan ikke være medlem av noen grupper for å slette brukeren sin(6)

### Grupper - oppretting og administrering
#### Som en bruker vil jeg kunne opprette en gruppe til meg og mitt kollektiv, hvor jeg selv er administrator, slik at vi kan benytte oss av systemets funksjonalitet (10)
- Brukeren skal enkelt kunne lage en ny gruppe (7)
- Brukeren skal kunne gi eget navn til lagde gruppa (7)
- Administratoren skal kunne endre navn/beskrivelse til gruppa (5)

#### Som en gruppeadministrator vil jeg kunne administrere gruppemedlemmer, slik at nye personer i kollektivet kan bli med i vårt eksisterende system, og gamle kan fjernes. (10)
- Administratoren skal kunne invitere andre brukere de bestemmer vha. email (10)
- Administratoren skal kunne fjerne brukeren fra gruppa vha. en meny over gruppemedlemmer (8)
- Administratoren skal kunne fjerne brukeren fra gruppa vha. email (9)
- Systemet skal kunne lagre eventuell nødvendig statistikk om den fjerna brukeren (6)

#### Som en gruppeadministrator vil jeg kunne gi administrator-rolle til andre, slik at noen kan ta over hvis jeg forlater kollektivet (7)
- Administratorer kan kun være brukere som er medlemmer i gruppa (9)
- Brukeren skal kunne ha mulighet til å godta/avslå å bli administrator (3)

### Grupper - invitasjon og tilgjengelighet
#### Som en bruker ønsker jeg en oversikt over hvilke grupper jeg er invitert til, slik at jeg lett kan gå inn og bli med eller avslå å bli med i disse (9)
- Brukeren skal ha en oversikt over grupper som de er blitt invitert til, med navn på gruppe (9)
- Brukeren skal kunne se navn på administratoren som har invitert de (9)
- Brukeren skal kunne velge om de vil bli med i en gruppe som de er invitert til (10)
- Systemet skal fjerne invitasjoner som brukeren har svart på (8)
- Brukeren skal kunne velge å permanent ignorere invitasjoner fra en gruppe (3)

#### Som en bruker ønsker jeg en oversikt over hvilke grupper jeg er med i, slik at jeg enkelt kan navigere mellom disse (9)
- Brukeren skal kunne se en oversikt over alle grupper de er med i (10)
- Brukeren skal kunne få en oversikt over medlemmer i spesifikke grupper de er med i (7)

### Gruppefunksjonalitet - Handleliste
#### Som en bruker ønsker jeg å kunne opprette flere felles handleliste i gruppa, slik at vi kan planlegge handling til forskjellige formål effektivt innad i kollektivet (8)
- Brukeren skal kunne opprette en ny handleliste med navn/beskrivelse (10)
- Andre brukere skal kunne få en varsel/visning av at en ny handleliste er opprettet (2)

#### Som bruker ønsker jeg en oversiktlig måte å navigere mellom handlelister jeg er med på, slik at det er enkelt og effektivt å bruke (9)
- Brukeren skal kunne se navnet på handlelisten (10)
- Brukeren skal kunne se hvem som opprettet handlelisten (2)
- Brukeren skal kunne se ting som er i handlelisten (10)
- Brukeren skal få oversikt over alle handlelister de er medlem av i en gitt gruppe (9)
- Brukeren skal få oversikt over alle handlelister de er medlem av (2)

#### Som deltaker på handlelista skal jeg kunne lukke/slette handlelista (6)
- Skal bare kunne slette handlelista hvis den er tom (10)
- Medlemmer av handlelista skal få varsel når den lukkes (1)

### Som deltaker på handlelista ønsker jeg å kunne legge til, slette og endre status på gjenstander som må kjøpes inn, slik at - andre også kan se at det skal kjøpes (8)
- Deltakeren skal kunne legge til gjenstand med navn i lista (10)
- Deltakeren skal kunne fjerne gjenstander lagt til fra lista (10)
- Deltakeren skal kunne endre status på gjenstander lagt til i lista (urørt, skal kjøpe, kjøpt) (6)

### Gruppefunksjonalitet - Handleliste - Oppgjør
#### Som deltaker på handlelista ønsker jeg å kunne velge hvilke gjenstander jeg har kjøpt og opprette et oppgjør  (9)
- Deltakere skal få varsel/informasjon om at en annen deltaker avslutter deres del av handlingen (2)<
- Brukeren skal kunne velge hvilke gjenstander han har kjøpt og opprette et oppgjør med disse (8)

#### Som oppretteren av et oppgjør ønsker jeg å kunne velge hvilke av deltakerne på handlelista som skal betale for de forskjellige gjenstandene jeg har kjøpt, slik at noen som ikke bruker det jeg har kjøpt skal slippe å betale for det 
- Oppretteren skal kunne velge individuelt, eller alle på handlelista, som deltakere i oppgjøret(9)
- Deltakere skal få varsel/informasjon om de er satt som deltaker eller ikke (5)

#### Som oppretteren av et oppgjør ønsker jeg at oppgjøret viser hvem som skylder meg penger og hvor mye penger de skylder meg, slik at jeg har oversikt over det !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- Oppretteren skal kunne få en oversikt over deltakere som har sagt seg ferdig med handel, og hvor mye de har betalt
- Oppretteren skal kunne få oversikt over hvor mye noen skylder de, i forhold til betalinger

#### Som oppretteren av et oppgjør ønsker jeg å kunne bekrefte at en person har betalt, slik at han forsvinner fra oppgjøret (10)
- Oppretteren skal kunne velge at en person har betalt de (10)
- En bruker skal kunne gi informasjon at de har betalt, som oppretteren skal kunne bekrefte (10)

#### Som oppretteren av et oppgjør ønsker jeg å kunne sende ut en påminnelse til de som skylder meg penger, slik at deltakerne husker på å betale meg(3)
- Oppretteren skal kunne velge å sende en varsel til en bruker som skylder den penger(3)
- Systemet skal sende regelmessige varsler om gjeld overskrider en viss tid (1)

#### Som en bruker ønsker jeg et sted å holde oversikt over hvilke oppgjør jeg har opprettet og deltar på, slik at akkurat det jeg nettopp sa (8)
- En oppretter skal kunne se tidligere oppgjør (7)
- En bruker skal kunne se en liste over oppgjør der de skylder penger, og hvor mye (8)

#### Som en bruker ønsker jeg å måtte godkjenne deltakelse i eventuelle oppgjør folk prøver å legge meg til i, slik at jeg selv har kontroll på hva jeg skal betale for (6)
- Brukeren skal kunne få varsel om en annen bruker legger de til i et oppgjør (4)
- Brukeren skal kunne godta/avlså å være del av oppgjøret (8)
- Brukeren skal kunne ha oversikt over “påståtte” oppgjør med hvor mye som skyldes, og informasjon (8)

### Gruppefunksjonalitet - Newsfeed
#### Som deltaker i en gruppe ønsker jeg en vegg å kunne publisere informasjon til de andre i kollektivet, slik at det kan være informasjonsflyt i kollektivet (7)
- Brukeren skal kunne få oversikt over hendelser i handlelister, gjøremål og oppgjør i gruppe-feed (2)
- Brukeren skal kunne får oversikt over annen viktig informasjon (fjerning av medlemmer, endring av administrator, mm.) i sin feed (1)
- Brukeren skal kunne få oversikt over wallposts (tekstpublikasjoner av  de andre brukerne) i sin feed (10)

### Gruppefunksjonalitet - Gjøremål
#### Som bruker vil jeg opprette et gjøremål for gruppa med dato for utførelse og informasjon, slik at alle i gruppa kan se hva som skal gjøres(7)
- Oppretteren skal kunne opprette et enkelt gjøremål(10)
- Oppretteren skal kunne gi det opprettede gjøremålet en tittel og tilleggsinfo (9)
- Oppretteren skal kunne gi det opprettede gjøremålet en dato for når gjøremålet skal være ferdig (6)
- Brukere som er medlem av gruppa gjøremålet blir lagt til i skal få informasjon om at gjøremålet er opprettet (4)
	
#### Som bruker vil jeg opprette et repeterende gjøremål med syklus og informasjon, slik at alle i gruppa kan se hva som alltid trengs å gjøres (5)
- Oppretteren skal kunne opprette gjøremål, og sette dette som repeterende (10)
- Oppretteren skal kunne sette en dagssyklus på det repeterende gjøremålet (i. e. gjøremålet skal oppdateres pr. x dager) (10)
- Systemet skal fjerne all tilleggsinformasjon fra gjøremålet i forhold til dagssyklusen (7)

#### Som bruker vil jeg sette status på et gjøremål, slik at alle kan se at jeg skal gjøre/har gjort gjøremålet (7)
- Brukeren skal kunne sette status på et opprettet gjøremål (skal gjøre/gjort) (10)
- Oppretteren/alle medlemmer av gruppa skal få varsel/informasjon om status satt av en bruker (3)

### Gruppefunksjonalitet - Statistikk
#### Som bruker vil jeg se statistikk over gruppa jeg er medlem i, slik at jeg kan ha en oversikt for personlige grunner (7)
- Brukeren skal kunne se matematisk (tallbasert) statistikk over funksjoner i gruppa (4) 
- Brukeren skal kunne se visuell (grafbasert) statistikk over funksjoner i gruppa (8)
- Brukeren skal kunne spesifisere hvilken statistikk de ønsker å se (6)

#### Som bruker vil jeg se statistikk over gjøremål som er gjort i gruppa, slik at jeg har en oversikt over det(6)
- Brukeren skal kunne få statistikk over tidligere gjort gjøremål i gruppa(8)
- Brukeren skal kunne ha oversikt over frekvensen av medlemmer av gruppa som gjør repeterende gjøremål(5)

#### Som bruker vil jeg se statistikk over ferdige og nåværende oppgjør i gruppa(5)
- Brukeren skal kunne få statistikk over medlemmer som legger ut, skylder, eller er i null, og frekvensen av disse(7)
- Brukeren skal kunne få oversikt over personlige oppgjør(4)

#### Statistikk(8):
- Hvor ofte du kjøper TING(8)
- Hvem som skylder hvor mye (10)
- Hvem som gjør hvor mye gjøremål (7)

#### IKKE FUNKSJONELLE KRAV:
- SQL-INJECTION (9)
- Cross-site scrpting (9)
- Transaksjoner (6)
- HTTP status returns på void service (6)
- Code Coverage (5)
- Responstid (7)
- RAPPORT/DOKUMENTASJON (10)

## Domain Model

![Team 3 Domain Modell](https://github.com/bjornkpu/HouseholdManager-Team3/blob/master/HHM%20-%20Domenemodell.jpg)


# System

## Architecture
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
### MemberService
**rest/groups/groupId/members**
* GET   
  * Gets all members in a given group.
* POST
  * /{email}/ - Invites a user to a given group.
* PUT
  * /{email}/{status} - Changes a user status within a group.
* DELETE
  * /{email} - Deletes a member from the group
### DispursementService
**rest/groups/{groupId}/disbursement/**
* GET 
  * /{user_email}/user - Gets the dispursments from a user in a group
* POST
  * Adds a dispursement to a user in a given group.
* PUT
  * /{userEmail}/{response} - Changes the status of a dispursement
### GroupService
**rest/groups/**
* GET
  * Gets all the groups in database
  * /{groupId} - Gets an given group
  * /{email}/invites - gets all the invites to a user
  * /list/{email} - Gets all the groups a user is a member of.
  * /balance/{groupId} - Gets the group balance.
  * /payment/{groupId}/{email} - Gets payment by a member
* POST
  * Adds a group to the database.
  * /newPayment/ - Adds a new payment two group.
* PUT
  * /{groupId} - Updates a group
  * /updatePayment/{payId} - Updates a payment
  * /updateBalances/{groupId}/{email1}/{email2}/{amount} - Updates a payment between two members.
* DELETE
  * /{groupId} - Deletes a group
### NotificationService
**rest//notifications/{userEmail}"**
 * GET
   * Gets all the notifications to a user.
 * PUT
   * Sets a notification to seen
   * /seenAll/ - Updates all notifications to seen.
### SessionService
**rest/session/**
 * GET
   * Gets a session
 * POST
   * Creates a session
 * DELETE
   * Deletes a session
### ShoppingListService
**/groups/{groupId}/shoppingLists/**
 * GET
   * Gets all the shoppinglists connected to a group.
   * Gets all the shoppinglists connected to a user and group.
   * /{shoppingListId}/ - Gets a shoppinglist with id.
   * /{shoppingListId}/items - Gets the items in a shoppinglist.
   * /{shoppingListId}/items/{itemId} - Gets an item in the shoppinglist.
   * /{shoppingListId}/users - Gets all the user connected to a shoppinglist.
 * POST
   * /addShoppingList/ - Adds a shoppinglist.
   * /{shoppingListId}/items - adds a item to shoppinglist.
   * /{shoppingListId}/users - Adds  users to a shoppinglist.
   * /{shoppingListId}/users/{userId} - adds a user to a shoppinglist.
 * PUT
   * Updates a shoppinglist.
   * /items/{status} - Updates the status of a item.
 * DELETE
   * /{shoppingListId} - Deletes a shoppinglist.
   * /{item} - deletes an item in a shoppinglist.
   * /{shoppingListId}/users/{userId} - Removes a user from a shoppinglist.
### StatisticsService
**/groups/{groupId}/statistics/**
 * GET
   * Gets statistics chores per user
   * /costs/ - Gets dispursements cost per user.
   * /choreStatus/ - Gets chore status.
   * /userDebt - Gets the user debt.
### TaskService
**/groups/{groupId}/task/**
 * GET
   * Gets all chores.
   * /{choreId}/ - gets an chore
   * /CompletedBy/{choreId} - Gets who the chore is completed by.
 * POST
   * Adds a chore.
 * PUT
   * /CompletedBy/{choreId} - Updates a chore with completed by.
   * /{choreId} - Updates a chore.
 * DELETE
   * /{choreId} - Deletes a chore.
### UserService
**rest/user**
 * GET
   * /{email} - gets an user
   * /emailCheck/{email} - Check if a email is valid.
 * POST
   * Adds a user
 * PUT
   * /{user} - updates a user.
   * /forgotPw/{toEmail} - Resets a password
 * DELETE
   * /{email} - Deletes a user
### WallpostService
**rest/wallposts**
 * GET
   * /{groupId} - gets all the wallposts to a group.
   * /{groupId}/{email} - gets all wallposts from a user
 * POST
   * Posts a wallpost.
 * DELETE
   * Deletes a wallpost.

## Database
![ER diagram](https://scontent-arn2-1.xx.fbcdn.net/v/t35.0-12/27393346_10155969006845930_873151064_o.jpg?oh=77fc60afee6406417ee5087bc906827c&oe=5A6ED050)
[Original picture here](https://scontent-arn2-1.xx.fbcdn.net/v/t35.0-12/27393346_10155969006845930_873151064_o.jpg?oh=77fc60afee6406417ee5087bc906827c&oe=5A6ED050)

## Javadoc
[JavaDoc](https://bjornkpu.github.io/HouseholdManager-Team3/)

## Installation
### Installation 

- Download and install [GIT](https://git-scm.com/downloads)
- [Download Maven](https://maven.apache.org/download.cgi). This is required to run the server locally
- [Install Maven](https://maven.apache.org/install.html)
- Create a new folder for the project files to be downloaded to, or select an already existing one.
- Right click your folder window and choose `GIT Bash here`
- Type `git clone git@github.com:bjornkpu/HouseholdManager-Team3.git` and press Enter
- Wait for the clone/download to finish
- Type `mvn tomcat7:run` in your GIT Bash command shell.
- Wait for the last line to say `INFO: Starting ProtocolHandler ["http-bio-8080"]`
- The server should now be running and you can start your Household Manager experience at [http://localhost:8080/scrum/Login.html](http://localhost:8080/scrum/Login.html)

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
  
Testing the design of application is done through user-tests. See [User tests](#wiki-content).  
  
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

## Frequently Asked Questions

### Log-in, user profile and password
#### I lost my password, how do I get a new one?
- In the log-in screen, write your e-mail address into the e-mail field.
- The `Login` button must be pressed at least once for the `Forgotten your password` link to appear.
- When pressing `Forgotten your password`, the system will send a new password to the provided e-mail.

#### How do I edit my account information and password once logged in?
- If it's your first time logging in, you will not be a member of any groups. The default window is then your user profile.
- If not, click the top right account icon dropdown menu in the top right corner and select `Profile`.
- Click `Edit information` to edit your name and phone number.
- Click `Change password` to edit your password. A new password will be sent to the e-mail registered to your account.

### Groups
#### I'd like to create a new group, how do I go about this?
- Navigate to your user profile page.
- Click the `Create groups` button located under the bottom left **Groups** section.
- Select a name for your group in the pop-up window and click `Ok`.
- You should now be sent to your newfound group's `Feed` page.
- You are by default the administrator of your group.

#### I want to administer the members of my group, what are my options?
- To **invite**, your invitee must be a **registered user** of Household Manager.
- To **invite**, **remove** and **promote**, you need to be an **administrator** of the group.
- Navigate to your group. Click the `group dropdown icon` in the top navigation bar and select your group.
- Select `Group settings` in the left sidebar.
- **Invite:** Provide your friend's registered e-mail address in the designated input field and click `Invite`.
- **Remove:** Press the `Remove` button to the right of the member's name.
- **Promote:** Press the `Promote` button to the right of the member's name.

### Shopping
#### I want to create a shopping list to share with my group. How do I go about this?
- Navigate to your group. Click the `group dropdown icon` in the top navigation bar and select your group.
- Select `Shopping` from the left sidebar.
- Click `Create shopping list`.
- Mouseover the `Add participants` button to select which of your group members to share the list with.
- Once participants are added, they can be removed by clicking the `remove`button next to their names.
- Confirm the list by again clicking the `Create shopping list`. 

#### I want to signal to the other shopping list participants that I'm going to buy an item. How may one doth such things?
- Navigate to the group the shopping list is located in. Click the `group dropdown icon` in the top navigation bar and select your group.
- Select `Shopping` from the left sidebar.
- Click the `Overview of shopping lists` button
- Choose the shopping list you'd like to view using the `Select shopping list` button
- Select an item from the shopping list, click `Assign item`
- To unassign the item, click `Unassign item`

#### I've bought some items from a shopping list, how do I share the receipt?


Helpful pages for WIKI-editing in the **Markdown** format:

[Markdown user help](https://gitlab.stud.iie.ntnu.no/help/user/markdown#wiki-specific-markdown)

[Markdown Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#links)
