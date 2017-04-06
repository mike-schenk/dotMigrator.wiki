Welcome to the dotMigrator wiki!

Each target data store that will be managed with dotMigrator is expected to have an associated journal of migrations that have been applied.

Migrations can be either scripts (such as .SQL scripts) or executable code and are expected to be maintained in source control with the application code that requires the target database.

With inspiration from:
* Flyway
* DbUp
* DSMigrator
* Several other similar tools