## Description
The MyAssays.Script.TestBed solution facilitates the creation, development and debugging of MyAssays Desktop scripts with Visual Studio in preparation for their integration within a MyAssays Desktop protocol. With this solution a script developer can use the convenience of VS to create the script, debug it using VS.  When the script is working as expected, the script code can be manually copied and pasted to the MyAssays Desktop protocol using MyAssays Analysis' Code Editor.

## Quickstart
The MyAssays.Script.TestBed solution contains is a simple console project (MyAssays.Script.TestBed.csproj) and core class-library project (MyAssays.Script.TestBed.Core.csproj). Build the solution and start the console app with standard VS debugger. All required NuGet references should be automatically restored with the first launch. If all restored/built successfully, console with next output will be shown:
```
Hello world
Script execution complete. Press any key to exit.
```
Current status indicates that the test protocol calculated successfully with test script code.

## Starting point
The current solution already have all required references added and source code ready to work. Developer can use `Script.cs` file to develop the script content. It's important to not change any code outside of this class to be sure that whole solution has functionality similar to the original MyAssays Analysis engine.
Code from ExecuteScript() method can be simple paste to `Code` section at `Script` report element. 

## Add new test protocol
Currently, only one test protocol added to the current solution (ELISA (96 well)). Any new protocol can be added to `Protocols` directory as Content with `Copy always` build action. Also, change `ProtocolFilePath` constant value at `Script.cs` file to the one that should be use 

## Namespaces and References
If the developer would like to use any additional namespaces or references, they can be added to MyAssays.Script.TestBed project and use as usual with VS. However, they should be manually added to related sections in `Script` report element to make code valid within `MyAssays Analysis`. Default next namespaces with their references added to `Script` engine:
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