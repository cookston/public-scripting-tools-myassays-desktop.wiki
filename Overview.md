## Description
The MyAssays.Script.TestBed solution facilitates the creation, development and debugging of MyAssays Desktop scripts with Visual Studio in preparation for their integration within a MyAssays Desktop protocol. With this solution a script developer can use the convenience of VS to create the script and debug it using the many capabilities of VS.  When the script is working as expected, the script code can be manually copied and pasted to the MyAssays Desktop protocol using MyAssays Analysis' Code Editor.

## Requirements
* Visual Studio 2017/2019 (not verified on earlier versions)
* .NET 4.7.2 installed

## Setup Additional Package Source
In Visual Studio add the additional package source:
https://myassays.pkgs.visualstudio.com/_packaging/MyAssays.Common/nuget/v3/index.json

In VS2019 this is performed using: **Tools | NuGet Package Manager | Package Manager Settings | Package Sources**
and then add 
**https://myassays.pkgs.visualstudio.com/_packaging/MyAssays.Common/nuget/v3/index.json**

## Working with the Solution 
The solution contains all required references and scaffolding code to build a script.  

The script developer can use the **Script.cs** file to develop the script content. It is important to **not change any code outside of this file**; this will ensure that whole solution has functionality similar to the original MyAssays Analysis engine.

To integrate your completed script into a MyAssays Desktop protocol, simply copy and paste the script code contained within the **ExecuteScript()** method to the MyAssays Desktop Code Editor (see https://myassays-my.sharepoint.com/:w:/p/cook/ETMFfwqrO2ZMmyZBDB4qONIBHN6KvtZbpO3y_-xYrdr-Vg?e=6lRLsV)

## Solution Summary

The MyAssays.Script.TestBed solution contains two executable projects - these are the test client applications:
- MyAssays.Script.TestBed.ConsoleOut.csproj
- MyAssays.Script.TestBed.ReportOut.csproj

Both **ConsoleOut** and **ReportOut** will execute the script code (as defined in **Script.cs**).  

**ConsoleOut** will output the output of the script to the console, whereas **ReportOut** will output the results to a rendered report file (such as XML or XLSX).  **ConsoleOut** is useful to get started and to test the basics, if you are not outputting to the MyAssays Desktop report then **ConsoleOut** should be sufficient.  

If you are building a script that outputs to the MyAssays Desktop report then use **ReportOut**.  This will create the complete report including the output of your script code and then render the report to a target output (such as XML or XLSX)

In addition a core class-library project (MyAssays.Script.TestBed.Core.csproj) provides the core implementation.
The solution contains a solution folder named **Script** this contains the **Protocols** sub-folder (which contains protocols associated with the script in development) and the **Script.cs** file.

The **Script.cs** file is the place to enter your script under development.  This file is shared between the two executable projects (ConsoleOut and ReportOut) to make it easy to switch between test client applications.

Both **ConsoleOut** and **ReportOut** contain their own **Config.cs** file.  These files define how the client is configured.  For **ConsoleOut** this is simply the protocol file with which the script will be ran against (as appearing under the solution folder Script\Protocols).  For **ReportOut** a ScriptId is used to identify the location of where the output from the script will be inserted into the MyAssays Desktop report.  Also, the ReportOutType setting can be used to specify XML ReportOutExportType.Xml) or XLSX output (ReportOutExportType.Xlsx).  Set this to the type of output of interest.

Note, any method should be implemented **inside** of the ExecuteScript method (rather than traditional separate methods).  This is important otherwise the script might not find the method.

    public class Script : ScriptBase
    {
        public void ExecuteScript()
        {
            void Method1()
            {
            }

            Method1()
        }
    }




## Quick Start
To get started set the start-up project as **ConsoleOut**.  
Build the solution and start the console app with standard VS debugger. All required NuGet references should be automatically restored with the first launch. If all restored/built successfully, console with next output will be shown:
```
Hello world
Script execution complete. Press any key to exit.
```
This status indicates that the script code was successfully executed with the specified protocol.

Refer to **Script.cs** to see the script that was executed. From here it can be seen that the **ExecuteScript** method contains the script under development.  

To test the same script with **ReportOut** change the start-up project to **MyAssays.Script.TestBed.ReportOut.csproj** and run the project.  Note, in this case XML output will be produced (and opened with the default viewer).  To change the report output to XLSX set, change the **ReportOutType** setting in the **Config.cs** to **ReportOutExportType.Xlsx**.  In this case you can see that the script output is inserted at the start of the Excel document.


## Test protocol
The default test protocol is ELISA (96 well) - this is stored within the Protocols folder of the Script solution folder. Further protocols can be added to **Protocols** directory as Content with **Copy always** build action. To execute the script with a different folder set the Also, change **ProtocolFilePath** constant value in the **Config.cs** of the associated client project.  Alternatively an absolute file path can be specified using **ProtocolFilePath**.

## Namespaces and References
To add any namespaces or references, and them to MyAssays.Script.TestBed project in the usual way. In addition these assemblies and namespaces should be defined within the Script element within the MyAssays Analysis application. See https://myassays-my.sharepoint.com/:w:/p/cook/ETMFfwqrO2ZMmyZBDB4qONIBHN6KvtZbpO3y_-xYrdr-Vg?e=6lRLsV for more details.

Default next namespaces with their references added to **Script** engine:
```
System
System.Linq
System.Collections
System.Collections.Generic
System.IO
MyAssays.Data.Layout
System.Text
MyAssays.Data
MyAssays.Data.Pmc
MyAssays.Data.Persistence
MyAssays.Data.Xml
```