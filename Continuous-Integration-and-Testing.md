# Continuous Integration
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

# Testing and Code Coverage
## Testing
This project has implemented automatic unit-testing on the methods which has the biggest impact on the overall functionality of the system. This makes it easier to catch errors and changes which interrupts with the system performance.    
  
Status of last build: [![Build Status](https://travis-ci.org/bjornkpu/HouseholdManager-Team3.svg?branch=master)](https://travis-ci.org/bjornkpu/HouseholdManager-Team3)  
  
Testing the design of application is done through user-tests. See "INSERT LINK TO USER TEST".  
  
Service class (REST) testing is handled through creating HTTP-requests using tools such as Postman and curl.
  
## Code Coverage
The project uses [codecov.io](https://codecov.io) for code coverage statistics.   
 
 
| Package      | Total Coverage | Tracked Files | Lines Hit     | Lines Partial| Line Missed|
|--------------|----------------|---------------|---------------|--------------|------------|
| src/main/java|    48.06%      |     2430      |       1168    |      172     | 1090       |
|              |                |               |               |              |            |
  
For more detailed and updated stats: [Team 3 Codecov.io](https://codecov.io/gh/bjornkpu/HouseholdManager-Team3)
