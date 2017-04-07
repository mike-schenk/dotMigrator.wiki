# Schema comparison tools aren't enough
Two problems: 
1. avoiding data loss
1. different migration scripts for different targets

# SQL is the DSL
Instead of inventing a fluent interface or other DSL to describe the data structure, SQL is already a complete language for making the changes needed in a SQL database

# SQL isn't always enough
Sometimes data structure changes mean that data needs to be re-processed in some way through application code which can't easily be done in SQL.

Or even if it can be done in SQL, it would mean re-writing code that already exists in the application code

# Relational databases aren't the only thing
Other data storage systems such as document databases, or maybe even filesystems hold data structures that may need to be declared up-front, or at least contain data whose "shape" needs to change during application upgrades.

# Data structure changes are source code
... and should be in source control with the application code. It should be possible to compare tagged releases and see a textual representation of the data structure changes between them.

# Branching is o.k.

# Setting up a development environment should be easy

# Rollback is rarely realistic

# Transactions don't always work
Some migrations can't be done as part of a transaction simply due to database limitations.
Sometimes the amount of data that needs to change is too large to effectively manage in a single transaction.

# Minimizing application downtime is important