# C# Notes

> This is an ongoing learning repository for C# and .NET. I update it as I explore the language, so the notes grow over time.

.NET is Microsoft's platform for building and running applications, and C# is the most widely used language for building them.

## Setup

Create a new console project:

```bash
dotnet new console -o app
```

### What it means

- `dotnet` → the .NET CLI (Command Line Interface)
- `new` → create a new project
- `console` → use the console (terminal) application template
- `-o` → output folder
- `app` → name of the folder to create

C# applications are normally built as organized projects managed through a `.csproj` file from the start, unlike a single Python or JavaScript script.

You build and run the project using:

```bash
dotnet build   # compile only
dotnet run     # compile (if needed) and run
```

When creating a new project, you choose the type of application you want to build:

- Console application (terminal/CLI)
- Web application or Web API
- Windows desktop GUI application
- Other project types

Based on the template you choose, .NET generates the appropriate project structure and `.csproj` configuration. This is why you start with `dotnet new <template>` instead of creating source files manually.

### Project Structure

```text
app/
├─ Program.cs      ← You write code here
└─ app.csproj      ← Project configuration
```

### app.csproj

The `.csproj` file contains:

- Project metadata
- Dependencies (NuGet packages)
- Build settings
- Target framework configuration

It is conceptually closer to `package.json` in Node.js.

## Project Types

### Console Application

```bash
dotnet new console -o app
```

Creates a console application. Console applications are commonly used to build:

- Command Line Interface (CLI) tools
- Terminal utilities

### Web API

```bash
dotnet new webapi -o api
```

Creates a web application / REST API project.

### Windows Desktop GUI Application

```bash
dotnet new wpf -o desktop
```

Creates a Windows desktop GUI application using WPF (Windows Presentation Foundation). WPF runs on Windows only.

---

## Basics

### Hello World

The console template generates a `Program.cs` like this:

```csharp
Console.WriteLine("Hello, World!");
```

### Console.WriteLine()

`Console.WriteLine()` writes text to the console and adds a new line at the end.

### Console.Write()

`Console.Write()` writes text to the console without adding a new line. Subsequent output appears on the same line.

## Important

Dynamic typing:

- Types are attached to values.
- Types are checked at runtime.

Static typing:

- Every variable has a declared or inferred type before the program runs.
- Types are checked at compile time.

C# is statically typed. Using `var` still gives the variable a fixed type, inferred by the compiler.

`Write()` and `WriteLine()` are static methods of the `Console` class, so they can be called directly on the class without creating an object.

If a method is not static (an instance method), you must first create an object (instance) of the class before you can call that method.

The same concept exists in JavaScript. To call a method directly on a class, it must be a static method; otherwise, you must create an object first and call the method on that object.
