# Movie Collection

A personal movie-collection tracker built with ASP.NET Core MVC. Movies have
a category, title, year, director, and rating, plus lending fields (`LentTo`)
and notes, with validation enforced through data annotations on the model.
Entries can be added, edited, and removed through Razor views backed by
Entity Framework Core and SQLite.

Built for a university web development course (spring 2021). Upgraded July
2026 from .NET Core 3.1 / EF 5 to **.NET 10 (LTS) / EF Core 10** with a
minimal-hosting `Program.cs`; unused SqlServer/scaffolding packages dropped.

## Stack

- ASP.NET Core MVC on .NET 10 (C#)
- Entity Framework Core 10 with SQLite (`MovieCollectionDb.sqlite`,
  committed — it is the seeded app data)
- Bootstrap front end, client-side validation via jQuery Validation

## Running locally

Requires the .NET 10 SDK.

```bash
dotnet run
```
