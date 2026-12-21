# ASP.NET Core MVC — Lab 2

Academic .NET 6 MVC lab with student-management controllers, Razor views and view components.

**Repository:** `aspnet-core-mvc-lab-2`  
**Technology:** .NET 6, C#, ASP.NET Core MVC, Razor, view components  
**Visibility:** Public  

**Project status:** Historical learning project targeting .NET 6.

## Scope and learning outcomes

- Student-management model/controller examples with Razor views.
- View components and static web resources for practicing MVC separation.

## Project workflow

HTTP request → MVC controller → model → Razor view/view component.

## Repository structure

- [`Controllers`](Controllers)
- [`Models`](Models)
- [`ViewComponents`](ViewComponents)
- [`Views`](Views)
- [`UTCLab2.csproj`](UTCLab2.csproj)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

For a historical local build, use the compatible SDK in an isolated development setup:

```bash
dotnet restore UTCLab2.csproj
dotnet run --project UTCLab2.csproj
```

To validate compilation independently, run `dotnet build UTCLab2.csproj` after restoring packages.

## Maintenance and limitations

The original target is net6.0; review supported runtime versions and security before deployment, and use mock student data.

## Verification checklist

Restore and build the .NET 6 project in a historical SDK environment; verify sample student list and view rendering with synthetic data. Upgrade unsupported runtime before deployment.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
