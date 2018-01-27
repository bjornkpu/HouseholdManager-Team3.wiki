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