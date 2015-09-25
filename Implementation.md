# CREDITS:
This would not have been possible without the following reference:
http://www.troyhunt.com/2015/01/automating-web-hosting-creation-in.html

## Prerequisites:
* [MSBuild.Community.Tasks.Targets](https://github.com/loresoft/msbuildtasks/releases)
* [MSBuild.ExtensionPack.tasks](http://mikefourie.github.io/MSBuildExtensionPack/)
* Subversion or Tortoise SVN (required if you plan to use my Build Script)
* [Azure Powershell Installation](https://azure.microsoft.com/en-gb/documentation/articles/powershell-install-configure/)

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

## Web Application Setup:
1. Create a Folder on your Machine - Default folder location is C:\Projects\AzurePublishWebsite
2. Create a Web Application Project using Visual Studio - AzurePublishWebsite
3. Edit the web.config file to include the following App Settings:

`  
    <appSettings>
        <add key="ClientName" value="Client 1"/>
        <add key="DBName" value="DBNAME"/>
    </appSettings>
` <br/>

##  SQL Script Setup
1. Create a folder dbscripts in your AzurePublishWebsite Web App Project created in Web Application Setup.
2. Drop dbscript1.sql file from the Repository into the folder.

## Build Setup
1. Clone the Repository at C:\Projects\AzurePublishWebsite\build folder.

## Jenkins Setup
* Follow the instructions at Jenkins-ci.org.
* You will need Subversion Plugin installed
* Create a Jenkins Build ClientEnvironmentCreator with a Build Parameter of type String.
* Add a batch command createEnvironment.bat %1 (%1 stands for the build parameter)
* Create a Jenkins Build ClientEnvironmentRemove with a Build Parameter of type String.
* Add a batch command executeEnvironmentCleanup.bat %1 (%1 stands for the build parameter )
* Jenkins Interface
![Jenkins Interface](http://1drv.ms/1iQGc08)
* Queue a Create Environment Build and type the client name.
<iframe src="https://onedrive.live.com/embed?cid=C4EB7E169C7F7E01&resid=C4EB7E169C7F7E01%211176&authkey=AJ-Xzh2hmnKelHA" width="320" height="104" frameborder="0" scrolling="no"></iframe>
* Queue a Cleanup Environment Build and type the client name.
![CleanupEnvironment](http://1drv.ms/1FyKJ0X)

## Command Prompt Execution:
To create a new Environment - `createEnvironment.bat Client1` <br/>
To tear down an environment - `executeEnvironmentCleanup.bat Client1`