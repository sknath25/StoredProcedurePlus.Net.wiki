## Cannot be more simpler than this 

Here the very basic usages of the library will be demonstrated through the steps below.
1. Put the connection string in web.config file with the name "DbString".
```sh
<add name="DbString" connectionString="Data Source=YourServerNameOrIp;Initial Catalog=YourDatabaseName;Integrated Security=True;" providerName="System.Data.SqlClient"/>
```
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
4. Create the class which will be representing the stored procedure in code. And implement the abstract setup method to configure the mappings.
```sh
public class SpHelloWorld : StoredProcedureManager<SpHelloWorldParams>
{
    protected override void Setup(ProcedureConfiguration<SpHelloWorldParams> configuration)
    {
        configuration.Input.Maps(v => v.MyMessage).Out();
    }
}
``` 
5. Thats it then. You are good to go. Whenever and where ever you need to cal the stored procedure just call its Execute method and it will take care of everything for you.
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

## Stored procedure returning results
The example shown above was not returning any result sets. But in reality most of the time  we had to work with stored procedures returning different types of results like a scalar value or one or many table of results. In this section we will be going through very basic examples of such scenarios.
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

4. Like before, create the class which will be representing the stored procedure in code. And implement the abstract setup method to configure the mappings.
(Note: In this stored procedure we have not changed the input parameter settings so the same parameter class would serve here as well.) 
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