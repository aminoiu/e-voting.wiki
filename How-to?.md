## 1. Database
1. System requirements: **PostgreSQL 10**.
2. Create database (name = "**evoting**").
3. Create 2 database schema: **voting_data** and **blockchain**.
## 2. Run the project
1. Pull the repository from git (https://github.com/aminoiu/e-voting.git)
2. Import project in Intellij IDEA.
3. Make some adjustments in **application.properties**, if needed (database has another name, the database is running on another port...).
4. Run maven goal: **mvn generate-resources**. It will generate the database content.
5. Run project.
6. For testing, Postman can be used for sending interfaces, based on these interface specifications: [Interface specification](https://github.com/aminoiu/e-voting/wiki/Interface-specification)