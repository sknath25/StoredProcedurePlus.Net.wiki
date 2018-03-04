Welcome to the **StoredProcedurePlus.Net** documentation! 

Just start with the samples provided below to start working stored procedures in SQL database from any .Net project you would like to integrate with.

***
## Contents
1. [Installation](https://github.com/sknath25/StoredProcedurePlus.Net/wiki/1.-Installation)
2. [Hello World](https://github.com/sknath25/StoredProcedurePlus.Net/wiki/2.-Hello-World)
3. [Connection & Scope](https://github.com/sknath25/StoredProcedurePlus.Net/wiki/3.-Connection-&-Scope)
4. [Validations & Filters](https://github.com/sknath25/StoredProcedurePlus.Net/wiki/4.-Validations-&-Filters)
***

## Motivation

### 1 Back end Stored procedure <-> 1 .Net class

In everyday development of .Net projects/Application an average developer like me used to face same kind of repeated ADO.Net codes and almost every project's DAL layer. Writing such code every time is dumb, error prone, and absolutely not efficient in terms of productivity and time/cost management.

Could use Entity Framework but its a huge overhead, bulky and slow for the countless features that wont even required operating through just stored procedures.

Next is going back to ADO.NET. It's the most mature light weight and stable library to communicate with SQL server objects out there. but very generic thus offers no specialty or advantage for Stored procedures. So how about mixing some qualities of Entity framework and ADO.NET to just enable some smart coding, dedicated to make life easy working with stored procedures.

So, we have started working on StoredPrecurePlus.Net. Its uses ADO.NET inside and have some very attractive Entity framework like features minus the bulk & runtime overhead of it.

The concept is every class will be representing the stored procedures in the database and just each object of such classes will be actually triggering the stored procedures in database. It will be managing the rest of headaches for you like connections, transactions, commands and parameters all by itself, if configured properly off course.

### Unit testing

Mocking database operations in unit tests are difficult if not sort of confusing. StoredProcedurePlus.Net comes with its own inbuilt mocking infrastructure enabling passionate coders to mock & validate the very atomic level of database operations without using any database at all. Because we Too wanted to write bug free robust codes so its here. Tried to reduce the pain as much as possible.     


***
Note: The library built in .Net framework 4.5. So the projects running .Net versions below would likely to have compatibility issues but then again you can always download the source code and try on your own to make it compatible to your version of .Net framework. (The code is not documented yet. We are working on it.)
***
