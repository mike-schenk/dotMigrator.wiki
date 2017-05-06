Create an executable or include code such as the following in some part of your application that can run during installation or deployment:
```csharp
    // create an appropriate progressReporter
    var progressReporter = new ConsoleProgressReporter();

    // create SQL connection info
    var connectionInfo = new ConnectionProperties(DatabaseServer, DatabaseName, useWindowsIntegratedSecurity: true);

    // create our deployment journal and have it open its connection
    journal = new SingleTableJournal(connectionInfo, progressReporter);
    journal.Open();

    // create our script runner and have it open its connection
    runner = new ScriptRunner(connectionInfo);
    runner.Open();

    var scriptMigrationsProvider = new FileSystemScriptsMigrationProvider(
        Path.Combine(SqlScriptsPath, "scripts"), "*.sql",
        Path.Combine(SqlScriptsPath, "objects"), "*.sql",
        runner
    );

    migrator = new Migrator(journal, scriptMigrationsProvider, progressReporter, false);

    migrator.DeployOffline();
```
 