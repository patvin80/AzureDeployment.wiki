## Prerequisites:
* MSBuild.Community.Tasks.Targets
* MSBuild.ExtensionPack.tasks
* Subversion or Tortoise SVN (optional)

## Components:
0. Web Server with Jenkins Configured (optional if your Sales Team is a Command Line Guru)
1. ASP.NET Web Application with configurable Client Name.
2. A SQL Script with Schema and Data Creation Script.
3. A MSBuild Script to Package the Project (or any other Build Strategy)
4. A PowerShell Script that  
  1. Connects to Azure Subscription
  2. Creates a Web App unique to Client Name
  3. Creates a Database with the Client Name
  4. Build the Package and update the DB Connection and Client Name Configuration.
  5. Push the package to the Azure Web App.
5. Batch File to be invoked from Jenkins (or command line).

## Setup:
1. Create a Folder on your Machine - Default folder location is C:\Projects\AzurePublishWebsite
2. Create a Web Application Project using Visual Studio - AzurePublishWebsite
3. Edit the web.config file to include the following App Settings:

`  <appSettings>
    <add key="ClientName" value="Client 1"/>
    <add key="DBName" value="DBNAME"/>
  </appSettings>
`
4. 