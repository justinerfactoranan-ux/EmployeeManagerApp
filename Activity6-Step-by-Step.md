**Activity 6 — Employee Management System**

The supplied project uses ASP.NET Core MVC, .NET 8, Entity Framework Core, and SQL Server LocalDB. It includes the Employee model, ApplicationDbContext, connection string, EmployeesController, and all five employee views.

**1. Check the required software**

These steps follow the worksheet's Windows and Visual Studio 2022 setup.

Install these if they are missing.

- Visual Studio 2022 with the ASP.NET and web development workload.
- The .NET 8 SDK.
- SQL Server Express LocalDB.
- SQL Server Management Studio (SSMS).

In Visual Studio Installer, use Modify to add the workload. Under Individual components, select SQL Server Express LocalDB if it is missing. SSMS is a separate application.

**2. Extract and open the project**

1. Right-click EmployeeManagerApp.zip and choose Extract All.
2. Open the extracted EmployeeManagerApp folder.
3. Double-click EmployeeManagerApp.sln. It should open in Visual Studio 2022.
4. Wait for NuGet to restore the packages. If needed, right-click the solution in Solution Explorer and select Restore NuGet Packages.

The model, context, connection, controller, and views from worksheet Steps 1–5 and 7 are already included. The project has no migrations yet. Create the migration in the next step, as the worksheet requires.

**3. Create the database**

1. Open Tools > NuGet Package Manager > Package Manager Console.
2. At the top of that console, choose EmployeeManagerApp under Default project.
3. Enter this command and press Enter.

```powershell
Add-Migration InitialCreate
```

4. Wait until it finishes. A Migrations folder will appear.
5. Enter this command and press Enter.

```powershell
Update-Database
```

This creates EmployeeManagerDB and its Employees table in LocalDB.

If Add-Migration is not recognized, finish restoring packages, close and reopen Package Manager Console, and check the default project. If the connection fails, check that SQL Server Express LocalDB is installed.

**4. Run the app**

1. Press F5 or click the green Play button.
2. If Visual Studio asks to trust the ASP.NET Core HTTPS certificate, accept it for this local development app.
3. When the website opens, click View Employees or Employees in the navigation bar.
4. You can also add /Employees to the localhost address.

**5. Add employee records**

1. Click Create New.
2. Enter Ana Santos, IT, and 25000 in Full Name, Department, and Salary.
3. Click Create.
4. Create a second employee with Mark Reyes, HR, and 30000.

Use numbers without commas in the Salary field.

**6. Test the other buttons**

1. Click Details for Ana and check her information.
2. Return to the list.
3. Click Edit for Ana, change her salary to 26000, and click Save.
4. Create a third employee, Test Employee, IT, salary 20000.
5. Delete Test Employee and confirm the deletion.

The list should now contain Ana Santos and Mark Reyes.

**7. Verify the records in SSMS**

1. Keep the website running.
2. Open SQL Server Management Studio.
3. Use Database Engine as the server type.
4. Enter (localdb)\MSSQLLocalDB as the server name.
5. Use Windows Authentication and click Connect.
6. In Object Explorer, expand Databases > EmployeeManagerDB > Tables.
7. If the database or table does not appear, right-click Databases and select Refresh.
8. Right-click dbo.Employees and choose Select Top 1000 Rows.
9. Check that the two employees appear.

You can also select EmployeeManagerDB and run this query.

```sql
SELECT Id, FullName, Department, Salary
FROM dbo.Employees
ORDER BY Id;
```

**8. Take the required screenshot**

1. Show the Employees page with Ana and Mark.
2. Show the SSMS query results with those same records.
3. Resize the windows so the website and SSMS appear side by side.
4. Press Windows + Shift + S and capture both windows.
5. Save the picture as Activity6-SSMS.png.

Use a screenshot of your actual running app and database.

**9. Publish a new GitHub repository**

1. Keep this project in its own extracted folder.
2. In Visual Studio, choose Git > Create Git Repository.
3. Select your GitHub account.
4. Use EmployeeManagerApp as the repository name.
5. Set the repository visibility to Public.
6. Click Create and Push.

If you already initialized Git in this folder, use the Git Changes window to stage, commit, and push the files instead. A suitable commit message is “Created employee management app with EF Core and SQL Server”.

Do not put this project inside the SolidRefactoringLab repository.

**10. Submit both required items**

- The URL of the public EmployeeManagerApp repository.
- Activity6-SSMS.png showing the database results beside the website.

For your GitHub account, a repository named EmployeeManagerApp would have this URL after it is published.

https://github.com/justinerfactoranan-ux/EmployeeManagerApp

This URL is an expected address, not confirmation that the repository exists.

**If you use VS Code**

The source also works from a terminal on Windows once the .NET 8 SDK and LocalDB are installed. Open the extracted solution folder, then run these commands one at a time.

```powershell
dotnet tool restore
dotnet restore
dotnet ef migrations add InitialCreate --project EmployeeManagerApp --startup-project EmployeeManagerApp
dotnet ef database update --project EmployeeManagerApp --startup-project EmployeeManagerApp
dotnet run --project EmployeeManagerApp --launch-profile https
```

Follow Steps 5–8 above to test and capture your database. Use Source Control in VS Code to initialize, stage, commit, and publish a new public EmployeeManagerApp repository.

Reference for migrations and MVC scaffolding  
https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-model?view=aspnetcore-8.0&tabs=visual-studio
