# Employee Manager App

COMP 019 · Activity 6

ASP.NET Core MVC with Entity Framework Core and SQL Server LocalDB.

Employees have a full name, department, and salary. The app supports creating, viewing, editing, and deleting records.

## Run in Visual Studio 2022

1. Install the ASP.NET and web development workload, .NET 8 SDK, and SQL Server Express LocalDB.
2. Open EmployeeManagerApp.sln and let NuGet restore the packages.
3. Open Tools > NuGet Package Manager > Package Manager Console.
4. Choose EmployeeManagerApp as the default project.
5. Run:
   ```powershell
   Add-Migration InitialCreate
   Update-Database
   ```
6. Press F5 and click Employees.

The connection in appsettings.json uses Windows authentication and the EmployeeManagerDB database on (localdb)\MSSQLLocalDB.

## Check the database

Connect to (localdb)\MSSQLLocalDB in SQL Server Management Studio with Windows Authentication.

After creating employees in the website, query:

```sql
SELECT Id, FullName, Department, Salary
FROM dbo.Employees
ORDER BY Id;
```

## Run from the terminal

With .NET 8 SDK and LocalDB installed on Windows, run from the solution folder:

```powershell
dotnet tool restore
dotnet restore
dotnet ef migrations add InitialCreate --project EmployeeManagerApp --startup-project EmployeeManagerApp
dotnet ef database update --project EmployeeManagerApp --startup-project EmployeeManagerApp
dotnet run --project EmployeeManagerApp --launch-profile https
```

## Submission

Publish the source to a public GitHub repository. Submit its link and a screenshot showing actual SSMS query results beside the running website.
