GOAL: Adding database to the server side application

##Requirements:
- Add stable persistence capabilities to the system
- Add expressions should save to the database and fetch from there upon request
- The business logic should not changed

##Steps we need to take
1. integration with the DAL layer of Saturn72 in general and `IRepository` pattern implementation in particular
2. Create class library to manage `Entity Framework` database model
3. Use Entity framework module
4. Create Sql Project to hold the database objects for easy management
5. Update the service layer to use the created repository

###Integrate with Saturn72 Data Access Layer
####Create the database
- Launch `Sql Server Management Studio` and create new Sql Server database named `Calculator.DB`
- Open the solution, and under the server folder create new `SQL Server Database project` named `Calculator.Db` and perform the followings:
 1. Create new directory with the name `Tables`. This directory will hold our tables sql scripts
 2. Right-click the `Table` directory and choose to create new table, named it `Expression` and paste the script below
 ```sql
	CREATE TABLE [dbo].[Expression]
	(
		[Id]		BIGINT			NOT NULL PRIMARY KEY, 
		[Message]	NVARCHAR(100)	NOT NULL
	)
 ```
This will hold the data for our expressions.
 3. Create new directory named `Comparisons`
 - Go to Visual studio menu and click `Tools-> SQL Server -> New Schema Comparison...`
 - On the Select source Select the `Calculator.DB` project
 - On the select Target Add new connection to the `Calculator.DB` database your created earlier
 - Save the comparison to the `Comparison` directory you created in the `Calculator.DB` project
 - Click `Compare` and after visual studio finishes the comparison, choose update to update your database
 - For ore info on this topic see [[Working with SQL Database Project|Working with SQL Database Project]]


