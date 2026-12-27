# Car Dealership API

A small ASP.NET Core Web API for a dealership's vehicle inventory and client records. The project uses .NET 10, EF Core, SQLite and Swagger UI.

## Try it locally

From the repository root, use the .NET 10 SDK and the bundled lab database.

```powershell
cd kpback
dotnet restore
dotnet run --no-launch-profile -- --environment Development --urls http://localhost:5080
```

Open [Swagger UI](http://localhost:5080/swagger) or request [the inventory](http://localhost:5080/api/cars). Use sample data only. Writes persist in `autosalon.db`. The app does not apply migrations on startup.

## API surface

| Resource | Operations |
| --- | --- |
| [Cars](kpback/Controllers/CarsController.cs) | GET and POST on `/api/cars`, GET, PUT and DELETE on `/api/cars/{id}` |
| [Clients](kpback/Controllers/ClientsController.cs) | GET and POST on `/api/clients` |

For a local demo, submit this JSON to `POST /api/cars`, then list the cars again.

```json
{"brand":"Demo","model":"City","year":2024,"price":1250000}
```

The [data model](kpback/Entities) and [migration history](kpback/Migrations) show how the schema evolved. This coursework API has no access controls for client records. Keep it local and use fictional contacts.
