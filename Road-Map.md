# Version 1.0
* Support SQL Server target (done)
* Run SQL scripts via SQL Server SMO (done)
* Console reporter (done)
* TeamCity reporter to keep build log clean during deployments (done)
* Single-table journal with configurable table name
* Handle .SQL script migrations and stored code definitions from files (done)
* Handle .SQL scripts from assembly-embedded resources
* Handle migrations and stored code definitions written as code
* Distribute as NuGet package(s) with published symbols and source
* Ability to load test data
* Ability to re-apply all stored code definitions even if they are already up-to-date
* Separate "plan" and "deploy" phases to allow detection of needed downtime (done)
* Ability to identify specific migrations as "online" and options to run offline + online migrations, only offline migrations, or only online migrations. (done)

# Future versions
* Run SQL Server scripts via SQLCMD
* Run SQL Server scripts via ADO.Net
* Support RavenDb target
* Option to deploy migrations only up to a specified one, rather than all available migrations
* Support PostgreSQL target
* Support other targets
* Include label in deployment journal to track arbitrary release number/build number/etc.
* Improved console output