# YemekTarifleri (Recipe Site)

## Project Overview

A recipe website built with ASP.NET Core MVC (.NET 9) and Entity Framework Core on SQL Server. Visitors can browse and search recipes; a session-protected admin area lets the site owner add, edit and delete recipes and add categories.

The UI text is in Turkish.

## Features

- Home page that lists recipes, with filtering by category and a text search over recipe name and ingredients.
- Recipe list and recipe detail pages.
- Admin login (session based) with:
  - Add, edit and delete recipes
  - Recipe image upload (stored under `wwwroot/images`)
  - Assigning one or more categories to a recipe
  - Adding new categories
- EF Core migrations for the database schema.

## Technologies Used

- C#, ASP.NET Core MVC (`net9.0`), Razor views
- Entity Framework Core 9 (`Microsoft.EntityFrameworkCore.SqlServer`, `Microsoft.EntityFrameworkCore.Tools`)
- SQL Server
- Bootstrap-based layout (static assets under `wwwroot`)

## Project Structure

```
YemekTarifleriSitesi/
├── YemekTarifleriSitesi.sln
└── YemekTarifleriSitesi/
    ├── Controllers/   Home, Recipes, Admin controllers
    ├── Models/        Recipe, Category, RecipeCategory, ApplicationDbContext
    ├── Migrations/    EF Core migrations
    ├── Views/         Razor views (Home, Recipes, Admin, Shared)
    ├── wwwroot/       Static files and uploaded images
    ├── appsettings.json
    └── Program.cs
```

## Installation

Requirements: .NET 9 SDK and a SQL Server instance (for example SQL Server Express or LocalDB).

```bash
git clone https://github.com/halilekinc1/YemekTarifleri.git
cd YemekTarifleri/YemekTarifleriSitesi/YemekTarifleriSitesi
dotnet restore
dotnet ef database update
```

`dotnet ef` requires the EF Core CLI tool (`dotnet tool install --global dotnet-ef`).

## Configuration

**Database.** The connection string `DefaultConnection` in `appsettings.json` points to a local SQL Server (`Server=localhost`, database `YemekTarifleriDB_New`, Windows authentication). Override it for your environment, for example with an environment variable:

```bash
export ConnectionStrings__DefaultConnection="<your connection string>"
```

**Admin credentials.** The admin username and password are not stored in the repository. Login is refused until both are configured. Set them with .NET user secrets (development):

```bash
dotnet user-secrets set "Admin:Username" "<your admin username>"
dotnet user-secrets set "Admin:Password" "<a strong password>"
```

or with environment variables (`Admin__Username`, `Admin__Password`) in other environments.

> **Note:** Earlier versions of this repository contained hard-coded admin credentials in `AdminController.cs`. They remain in the Git history. If they were ever used anywhere, change them.

## Usage

```bash
dotnet run
```

Open the URL printed in the console (the launch profile uses `http://localhost:5234` and `https://localhost:7029`). The admin area is at `/Admin/Login`.

## Screenshots

No screenshots are included yet.

## Testing

The project has no automated tests.

## Future Improvements

- Replace the session-flag admin check with ASP.NET Core authentication and authorization.
- Validate uploaded image type and size.
- Add automated tests.
- Add a license (none has been chosen yet).

## License

No license has been specified for this repository.
