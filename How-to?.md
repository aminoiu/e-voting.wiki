## 1. Database
1. System requirements: **PostgreSQL 10**, **NodeJS-v12.13.1**.
2. Create database (name = "**evoting**").
3. Create 2 database schema: **voting_data** and **blockchain**.
4. After the NodeJS is installed, is necessary to install the Angular CLI. In a command line execute this command:<br>
            *npm install -g @angular/cli*
## 2. Run the project
1. Pull the repository from git (https://github.com/aminoiu/e-voting.git)<br>
In this repository you will found a parent pom, and 2 other maven projects. These are Frontend and Backend.
2. Import project in Intellij IDEA.
### Backend
3. Make some adjustments in **application.properties**, if needed (database has another name, the database is running on another port...).
4. Run maven goal: **mvn generate-resources**. It will generate the database content.
5. Run project (Backend module). The server address is: *http://localhost:8080.*
6. For testing, Postman can be used for sending interfaces, based on these interface specifications: [Interface specification](https://github.com/aminoiu/e-voting/wiki/Interface-specification)
### Frontend
7. Go to this path: *e-voting/Frontend/src/*. At this path, from command line run command: ***npm install***. This will install all Angular dependecies.
8. Run ***ng serve*** to lunch Frontend application. Frontend was started and could be accessed *http://localhost:4200*.
