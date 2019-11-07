First of all, _**IQueryable<T>**_ extends the _**IEnumerable<T>**_ interface, so anything you can do with a “plain” IEnumerable<T>, you can also do with an IQueryable<T>.

_**IEnumerable<T> is great**_ for working with sequences that are _**iterated in-memory**_

_**IQueryable<T>**_ allows for _**out-of-memory things like a remote data source**_, such as a database or web service.

The first important point to remember is IQueryable interface inherits from IEnumerable, so whatever IEnumerable can do, IQueryable can also do.

There are many differences but let us discuss the one big difference which makes the biggest difference. IEnumerable interface is useful when your collection is loaded using LINQ or Entity framework and you want to apply a filter on the collection.

Consider the below simple code which uses IEnumerable with entity framework. It’s using a Where filter to get records whose EmpId is 2.

````
EmpEntities ent = new EmpEntities();
IEnumerable<Employee> emp = ent.Employees;
IEnumerable<Employee> temp = emp.Where(x => x.Empid == 2).ToList<Employee>();
````
This where filter is executed on the client side where the IEnumerable code is. In other words all the data is fetched from the database and then at the client its scans and gets the record with EmpId is 2.


