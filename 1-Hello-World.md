## Simple stored procedure call which doesn't return any value ...

Here the very basic usages of the library will be demonstrated through the steps below. 

1. Put the connection string in web.config file with the name "DbString".
```sh
<add name="DbString" connectionString="Data Source=<YourServerNameOrIp>;Initial Catalog=<YourDatabaseName>;Integrated Security=True;" providerName="System.Data.SqlClient"/>
```
***
Note: "DbString" is the default. You can also have your own connection string name or the the connection string itself can be set into it. Advance section will be having details for it. 
***


2. Create a basic sample stored procedure in your database.
```sh
CREATE PROCEDURE SpHelloWorld
    @MyName varchar(100) = NULL, 
    @MyMessage varchar(250) = NULL OUT
AS
BEGIN
    SET NOCOUNT ON;
    SET @MyMessage = 'Hello world ' + @MyName
END
GO
```

3. Create a class which will represent the parameters of the stored procedures.
```sh
public class SpHelloWorldParams
{
    public string MyName { get; set; }
    public string MyMessage { get; set; }
}   
```

4. Create the class which will be representing the stored procedure in code and implement the abstract setup method to configure the mappings.
```sh
public class SpHelloWorld : StoredProcedureManager<SpHelloWorldParams>
{
    protected override void Setup(ProcedureConfiguration<SpHelloWorldParams> configuration)
    {
        configuration.Input.Maps(v => v.MyMessage).Out();
    }
}
```
***
Note: As long as the class name "SpHelloWorld" matches with the stored procedure name, there is no need to set the procedure name. Else, you can also set the procedure name. Advance section will be covering those details. 
***


5. Thats it then. You are good to go. Whenever and wherever you need to call the stored procedure, just call it's Execute method and it will take care of everything for you.
```sh
SpHelloWorldParams param = new SpHelloWorldParams()
{
    MyName = "<Your name>"
};
SpHelloWorld sp = new SpHelloWorld();
sp.Execute(param);
string msg = param.MyMessage; // The out parameters will be set in the mapped property and can be used from here.
```  

The variable "msg" now should have the value 
```sh
"Hello world <Your name>". 
```  

## Stored procedure returning results ...
The example shown above was not returning any result sets. But in reality most of the time we had to work with stored procedures returning different types of results like a scalar value or one or many table of results. In this section we will be going through very basic examples of such scenarios.
### Scalar procedures 
Lets now have a stored procedure that do return scalar string value ( It could be anything string was taken arbitrarily.)

1. Create a basic sample stored procedure in your database.
```sh
CREATE PROCEDURE SpHelloWorldScalar
    @MyName varchar(100) = NULL, 
    @MyMessage varchar(250) = NULL OUT
AS
BEGIN
    SET NOCOUNT ON;
    SET @MyMessage = 'Hello world ' + @MyName
    SELECT @MyMessage as MyMessage 
END
GO
``` 
 
3. Create a class which will represent the result of the stored procedures.
```sh
public class SpHelloWorldScalarResult
{
    public string MyMessage { get; set; }
}   
```

4. Like before, create the class which will be representing the stored procedure in code and implement the abstract setup method to configure the mappings.
```sh
public class SpHelloWorldScalar : StoredProcedureManager<SpHelloWorldParams>
{
    protected override void Setup(ProcedureConfiguration<SpHelloWorldParams> configuration)
    {
        configuration.Input.Maps(v => v.MyMessage).Out();
        configuration.CanReturnCollectionOf<SpHelloWorldScalarResult>();
    }
}
```
***
Note: In this stored procedure we have not changed the input parameter settings so the same parameter class would serve here as well.
***


5. There you go, and nothing else now we can just execute the stored procedure and get the result as shown in the example below.
```sh
SpHelloWorldParams param = new SpHelloWorldParams()
{
    MyName = "<Your name>"
};
SpHelloWorldScalar sp = new SpHelloWorldScalar();
sp.Execute(param);
List<SpHelloWorldScalarResult> resultset = sp.GetResult<SpHelloWorldScalarResult>().ToList();
string scalar_return = resultset[0].MyMessage; 
``` 

The variable "msg" now should have the value 
```sh
"Hello world <Your name>". 
```  

## Table returning stored procedures
Now, how about stored procedures returning table values! So describe such scenarios lets modify the stored procedure above and configure the stored procedure class accordingly to get heterogeneous values from database.

1. Create stored procedure in your database. This procedure is same with previous one except now its returning a table 
named "[IrisInput]".   
```sh
CREATE PROCEDURE [dbo].[SpHelloWorldQuery]
    @MyName varchar(100) = NULL, 
    @MyMessage varchar(250) = NULL OUT
AS
BEGIN
    SET NOCOUNT ON;
    SET @MyMessage = 'Hello world ' + @MyName
    SELECT @MyMessage as MyMessage
	SELECT [Id]
      ,[Sepal.Length]
      ,[Sepal.Width]
      ,[Petal.Length]
      ,[Petal.Width]
      ,[Species]
  FROM [IrisInput]
END 
``` 

2. Create a class which will represent the 2nd result of the stored procedures.
```sh
public class SpHelloWorldQueryResult
{
    public int Id { get; set; }
    public double Sepal_Length { get; set; }
    public double Sepal_Width { get; set; }
    public double Petal_Length { get; set; }
    public double Petal_Width { get; set; }
    public string Species { get; set; }
}  
```

3. Create a class representing the stored procedure and configure it accordingly.
```sh
public class SpHelloWorldQuery : StoredProcedureManager<SpHelloWorldParams>
{
    protected override void Setup(ProcedureConfiguration<SpHelloWorldParams> configuration)
    {
        configuration.ConnectionString = "Data Source=.;Initial Catalog=SQLML;Integrated Security=True;";
        configuration.Input.Maps(v => v.MyMessage).Out();
        configuration.CanReturnCollectionOf<SpHelloWorldScalarResult>();
        var config = configuration.CanReturnCollectionOf<SpHelloWorldQueryResult>();
        config.Maps(V => V.Petal_Length).HasParameterName("Petal.Length");
        config.Maps(V => V.Petal_Width).HasParameterName("Petal.Width");
        config.Maps(V => V.Sepal_Length).HasParameterName("Sepal.Length");
        config.Maps(V => V.Sepal_Width).HasParameterName("Sepal.Width");
    }
}
``` 
***
Note: The .Net class property cannot have the "." in its name but the database table is returning have used such naming convention. No problem, we can also configure with such flexibility and in the example above its has been shown. Later, we will be providing many such features in advance section of the documentation. 
***


5. That is it then. Now, lets execute the Stored procedure and get the values from it. 
```sh
SpHelloWorldParams param = new SpHelloWorldParams()
{
    MyName = "<your name>"
};
SpHelloWorldQuery sp = new SpHelloWorldQuery();
sp.Execute(param);
string outreturn = param.MyMessage;
List<SpHelloWorldScalarResult> resultset1 = sp.GetResult<SpHelloWorldScalarResult>(0).ToList();
string scalar_return = resultset1[0].MyMessage;
List<SpHelloWorldQueryResult> resultset2 = sp.GetResult<SpHelloWorldQueryResult>(1).ToList();

``` 
The variable "resultset2 " now should have contained all records returned from stored procedure.
***
NOTE: We have appended features starting from very basic examples. But, examples are independent. For example in the example above there is no need to have a scalar output or a out type parameter and can just return "resultset2" if that is intended. So, feel free to apply features as required.  
***
