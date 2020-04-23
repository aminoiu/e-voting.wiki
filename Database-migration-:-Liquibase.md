## Liquibase

### How Liquibase Works?

* Liquibase uses a _changelog _to explicitly list database changes in order. The changelog acts as a ledger of changes and contains a list of _changeSets _(units of change) that Liquibase can execute on a database.
* Liquibase tracks which changeSets have or have not been deployed in a tracking table called a **DATABASECHANGELOG**. If database does not already contain a tracking table, Liquibase will create it for you.
* Liquibase also prevents conflicts from different callers’ updates on a secondary table called **DATABASECHANGELOGLOCK**.

### How to add a new migration and deploy in evoting database?

1. A new migration is added to: `Backend/src/main/resources/db/changelog/blockchain/changes` (for **blockchain** schema), and to `Backend/src/main/resources/db/changelog/voting_data/changes` (for **voting_data** schema).
2. The path of the added migration is added to: `Backend/src/main/resources/db/changelog/blockchain/migration.xml` (for **blockchain** schema), and to `Backend/src/main/resources/db/changelog/voting_data/migration.xml` (for **voting_data** schema).
3. To deploy added migration a maven goal should be run: `mvn generate-resources`.