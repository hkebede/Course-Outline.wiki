Introduction to Database Development# 
Overview
What is Database?
What is Database System?
What is Relational Database Management System?
SQL SERVER 2012 Installation
•	Installation Type (Stand Alone, Cluster etc.)
•	Features (Client Tool (SSMS), Reporting, Integration, Analysis, Full text )
•	Accounts Used to Run Features
•	Instance VS Named Instance
•	Authentication mode (Windows vs Mixed Mode)
Microsoft SQL Server Management Studio 
•	File Menu
•	Standard Tool Bar
•	Object explorer
•	Template Explorer
•	Docking the window
Creating Database
•	Data File (.mdf)							Log File (.ldf)
•	Auto growth							File path
•	Owner
What are tables?
What are table Columns?
What are table rows?
Data Manipulation
•	DDL
o	Create			
Alter				
Drop
•	DML
Insert			
Update				
Delete
•	DCL
o	Grant			Revoke
•	DQL
o	Select 
•	Filtering
o	Column Filtering
	*(ALL)
	, (List of Colum Name separated by comma)
o	Row Filtering
	Where clause
•	>, >=, <=, <, !=
•	Like Operator
o	Wild card
	%
	_
	[]
•	IN Operator
•	Not IN
•	Between and 
	Having Clause
	Group BY Clause
	Order By clause
	Distinct 
	Top
•	Views
o	System View
o	User define View 
	Indexed View
•	Function
o	System Function
o	Built in Functions
	Rollup 
	Queb
	row_numer(), 
	rank(),
	ntile()?
	Aggregate Function ( max, min, Count ,AVG, sum)
o	User Define Functions
	Table Valued Function
	Scalar Function
o	
•	Stored procedure
o	Input Parameters
o	Input
o	Output Parameters
o	Optional/Default Parameters
o	Return Value
o	@@RowCount
•	Cursors
•	Triggers
•	CTE (Common Table expression)
•	Temporary Tables
o	
•	Mock Interview
•	Resume Preparation
•	Job Searching
 
•	Relational Database 
o	ER-Design
	Conceptual data model
	Logical data model
	Physical data model
o	Entity
	Weak Entity
	Attribute 
o	Constraints
	Primary Key Constraint
	Unique Key Constraints
	Foreign Key Constraints
	Null Constraints
	Check Constraints
	Referential Integrity Constraints
•	Cascade Update
•	Cascade Delete
o	Types of Relationship
	One to one
	One to Many
	Many to Many
o	Normalization
	First Normal
	Second Normal
	Third Normal
•	Join
o	Inner Join
o	Outer Join
	Left Join
	Right join
	Full Join
	Left Excluded Join
	Right Excluded Join
	Full Excluded
o	Cross Join
o	Self-Join

Mock Interview
Resume Preparation
Job Searching

 
Database Administering
History and Version of SQL Server
•	SQL Server 2014			SQL Server 2012
•	SQL Server 2008 R2			SQL Server 2008
•	SQL Server 2005			SQL Server 2000
•	SQL Server 7.0
Edition of SQL Server
•	Enterprise				Business Intelligence
•	Standard				Express
Installation
•	Installation Type (Stand Alone, Cluster etc.)
•	Features (Reporting, Integration, Analysis, Full text )
•	Instance VS Named Instance
•	Authentication mode (Windows vs Mixed Mode)
Maintenance Plan 
•	Full Backup
•	Differential Backup
•	Transactional Log Back up
Security
•	Group 
•	Log In
•	Roll
•	Authentication
o	Windows Mode
o	Mixed Mode(SQL Server Authentication)
High Availability
•	Clustering
•	Mirroring
•	Replication
o	Peer to peer
o	Transactional 
•	Log-Shipping
Performance tuning
•	Indexing
•	Partitioning
•	Execution Plan
•	SQL profiler

Mock Interview
Resume Preparation
Job Searching
SQL Server Reporting Service
SQL Server Reporting Service Architecture
•	Report Manager (Web Site to manage the report)
•	Report Builder (to Design the report BIDS or Report Builder 3.0)
•	Configuration Manager (Configure the report)
•	Report Server Databases (Default Database ReportServerDB and TempReportServerDB)
•	Data Source (Actual Data)
Configuring SQL Server Reporting Service
•	Service Account							Web Service URL
•	Database							Report Manager URL
•	E-mail Setting							Execution Account
•	Encryption Keys							Scale-out Deployment
Report Development Steps
•	Selecting tool							Selecting Data Source
•	Design the report						Test/Preview the report
•	Deploy the report						Administer the report
Reporting Development Tools
•	Business Intelligence Development Studio (BIDS)		Crystal Report
•	BIRT Eclipse							Report Builder
•	Jasper Report 
Designing Report Using Business Intelligence Development Studio (BIDS)
•	Project Type
o	Using Wizard 						Empty Project 
•	Solution (.sln)							Project (.cproj)
•	Report (.rdl)							Dataset (.rsd)
•	Using Query							Using Stored Procedure
•	Data Source (.rds)						Shared Data source
•	Shared Data Set							Report Parameter
•	Query Parameter
•	Report Type
o	Drop down report					Drill through report
Testing Report 
Deployment
•	Deploying Report						Deploying Datasets
•	Deploying Data Sources						Deploying Project
Administering Report
•	Report Manager						Linked report
•	Subscription							Scheduling
•	Security
Mock Interview				Resume Preparation		Job Searching

 
SQL Server Integration Services (SSIS)
What is package?
SSMS Import and Export
•	Saving Package as a file
•	Saving Package in SQL
DTS
Working with Business intelligence (BI) 
•	Solution
•	Projects
•	Extraction
o	Data source
o	XML
o	Excel
o	ODBC
o	SQL
o	Flat File
•	Transformation
o	Aggregate
o	Data Format Conversion
o	Merge
o	Sort
o	Row Count
•	Loading
o	Data Destination
o	XML
o	Excel
o	ODBC
o	SQL
o	Flat File
•	Control Flow and Data Flow 
•	Expression
•	Package Explorer
•	Variables and Configuration File

Mock Interview
Resume Preparation
Job Searching


