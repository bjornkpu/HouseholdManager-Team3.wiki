### Installation 

- Download and install [GIT](https://git-scm.com/downloads)
- [Download Maven](https://maven.apache.org/download.cgi). This is required to run the server locally
- [Install Maven](https://maven.apache.org/install.html)
- Create a new folder for the project files to be downloaded to, or select an already existing one.
- Right click your folder window and choose `GIT Bash here`
- Type `git clone git@github.com:bjornkpu/HouseholdManager-Team3.git` and press Enter
- Wait for the clone/download to finish
- Type `mvn tomcat:run` in your GIT Bash command shell.
- Wait for the last line to say `INFO: Starting Coyote HTTP/1.1 on http-8080`
- The server should now be running and you can start your Household Manager experience at [http://localhost:8080/scrum/Login.html](http://localhost:8080/scrum/Login.html)