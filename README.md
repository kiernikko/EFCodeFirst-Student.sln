# EFCodeFirstStudent

Minimal EF6 Code-First Console App (.NET Framework). Creates a localdb database and inserts one Student row.

## Run
1. Open `EFCodeFirstStudent.sln` in Visual Studio 2019/2022.
2. NuGet should restore `EntityFramework` automatically (v6.4.4). If not: Tools → NuGet Package Manager → Restore.
3. Press **Ctrl+F5**. On first run, DB `StudentDb_Minimal` is created; one student is inserted and printed.

## Files
- `Program.cs` – entry point
- `Student.cs` – model
- `SchoolContext.cs` – DbContext
- `App.config` – connection string for `(localdb)\MSSQLLocalDB`
- `packages.config` – EF6 dependency
- `EFCodeFirstStudent.csproj`, `EFCodeFirstStudent.sln` – project/solution
