# Schema comparison tools aren't enough
Two problems: 
1. avoiding data loss
1. different migration scripts for different targets

# SQL is the DSL
Instead of inventing a fluent interface or other DSL to describe the data structure, SQL is already a complete language for making the changes needed in a SQL database

# SQL isn't always enough
Sometimes data structure changes mean that data needs to be re-processed in some way through application code which can't easily be done in SQL.

Or even if it can be done in SQL, it would mean re-writing code that already exists in the application code

# Relational databases aren't the only places where data structure needs to be migrated

# Data structure definitions should be source-controlled like application code
