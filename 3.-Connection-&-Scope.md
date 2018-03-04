### Elements of managing Connection & Scope

##### 1. [Connection scope](#1-connection-scope-1)
##### 2. [Connection by connection string name](#2-connection-by-connection-string-name-1)
##### 3. [Connection by connection string](#3-connection-by-connection-string-1)

***

#### 1. Connection scope

Connection Scope is how the library managing connection scopes which includes 

- When to open an connection?
- How long it should keep it opened?
- When to close the connection?

The default scope is open the connection > Execute the procedure ? Close the connection/Return to connection pool. Default is when you do not specify it and just execute the procedure as shown in basic examples.

What we found in our performance tests that the default scope is most efficient for average usages All though it is possible to manage scope explicitly for any special scenario where you may want to manage and take control of openings and closing of connections. 

To control connection scope here are option that are available in the released version 

- ##### DisposeAfterEachExecution

  - Closes and the disposes the connection object after the execution.

  - Example : 

    ```sh
    SpHelloWorldParams param1 = new SpHelloWorldParams()
    {
        MyName = "<Your name 1>"
    };
    SpHelloWorldParams param2 = new SpHelloWorldParams()
    {
        MyName = "<Your name 2>"
    };
    SpHelloWorldParams param3 = new SpHelloWorldParams()
    {
        MyName = "<Your name 3>"
    };
    SpHelloWorldParams param4 = new SpHelloWorldParams()
    {
        MyName = "<Your name 4>"
    };

    SpHelloWorld sp = new SpHelloWorld();
      using (ConnectionScope scope = new ConnectionScope(ConnectionScopeTypes.DisposeAfterEachExecution))
    {
    	sp.Execute(param1, scope); // Initializes and opens the connection and then after execution it disposes the connection.
    	sp.Execute(param2, scope); // Re initialize and opens the connection again and then after execution it disposes the connection.
    	sp.Execute(param3, scope); // Same. 
    	sp.Execute(param4, scope); // Same.
    }// Close and dispose the connection
    ```

    Rest of the codes remains same. Its just you have to send the scope object while executing the stored procedure.

- ##### CloseAfterEachExecution

  - Closes the connection but dose not dispose it and leave the object as it is then for GC to manage.

  - Example:

    ```sh
    SpHelloWorldParams param1 = new SpHelloWorldParams()
    {
        MyName = "<Your name 1>"
    };
    SpHelloWorldParams param2 = new SpHelloWorldParams()
    {
        MyName = "<Your name 2>"
    };
    SpHelloWorldParams param3 = new SpHelloWorldParams()
    {
        MyName = "<Your name 3>"
    };
    SpHelloWorldParams param4 = new SpHelloWorldParams()
    {
        MyName = "<Your name 4>"
    };

    SpHelloWorld sp = new SpHelloWorld();
      using (ConnectionScope scope = new ConnectionScope(ConnectionScopeTypes.CloseAfterEachExecution))
    {
    	sp.Execute(param1, scope); // Initlizes & Opens the connection and after this execution it closes the connection.
    	sp.Execute(param2, scope); // Re opens the connection again and then after execution it closes the connection.
    	sp.Execute(param3, scope); // Same 
    	sp.Execute(param4, scope); // Same
    }// Close and dispose the connection
    ```
    ​

- ##### KeepOpen

  - Keep the connection object untouched after execution.

  - Example:

    ```sh
    SpHelloWorldParams param1 = new SpHelloWorldParams()
    {
        MyName = "<Your name 1>"
    };
    SpHelloWorldParams param2 = new SpHelloWorldParams()
    {
        MyName = "<Your name 2>"
    };
    SpHelloWorldParams param3 = new SpHelloWorldParams()
    {
        MyName = "<Your name 3>"
    };
    SpHelloWorldParams param4 = new SpHelloWorldParams()
    {
        MyName = "<Your name 4>"
    };

    SpHelloWorld sp = new SpHelloWorld();
      using (ConnectionScope scope = new ConnectionScope(ConnectionScopeTypes.KeepOpen))
    {
    	sp.Execute(param1, scope); // Initlizes & Opens the connection and after this execution it keep it opened.
    	sp.Execute(param2, scope); // Re uses the connection again.
    	sp.Execute(param3, scope); // Same 
    	sp.Execute(param4, scope); // Same
    }// Close and dispose the connection
    ```



#### 2. Connection by connection string name

If nothing is provided by default it will be looking for connection string name "DbString" from .config file.

But it is also possible to mention customized  connection string names as well. 

Example :

```sh
 public class SpHelloWorld : StoredProcedureManager<SpHelloWorldParams>
 {
     protected override void Setup(SpHelloWorld<SpHelloWorldParams> configuration)
     {
        configuration.ConnectionStringName = "<Custom connection string name>";
        // Rest of the code ...
     }
 }
```


#### 3. Connection by connection string

Connection string can also be set for database connectivity. 

Example:

```sh
 public class SpHelloWorld : StoredProcedureManager<SpHelloWorldParams>
 {
     protected override void Setup(SpHelloWorld<SpHelloWorldParams> configuration)
     {
        configuration.ConnectionString = "Data Source=<Database server>;Initial Catalog=<Database name>;Integrated Security=True;";
        // Rest of the code ...
     }
 }
```
> Note : If the connection name and connection string both configured at the same time then connection string will be having the priority ignoring the connection string name. 



