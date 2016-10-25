1. First define a String variable to store `database Connection String` and get the connection string which configured on `WebConfig` file.
````
private string connectionString;
this.connectionString = System.Configuration.ConfigurationManager.ConnectionStrings["sqlDatabase"].ConnectionString;

````
