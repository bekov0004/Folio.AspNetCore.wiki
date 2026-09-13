# Getting Started

## Installation

```bash
dotnet add package Folio.AspNetCore
```

Supports .NET 6, 7, 8, and 9.

## Pointing Folio at your OpenAPI document

The package doesn't care how you generate your OpenAPI document — it just renders whatever you point it at via `SpecUrl`. Any source works.

### Built-in `Microsoft.AspNetCore.OpenApi` (.NET 9+)

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();

var app = builder.Build();

app.MapOpenApi(); // publishes /openapi/v1.json

app.UseFolio(options =>
{
    options.RoutePrefix = "docs";           // UI will be at /docs
    options.SpecUrl     = "/openapi/v1.json";
    options.Title       = "My API";          // optional
});

app.Run();
```

### Swashbuckle

```csharp
builder.Services.AddSwaggerGen();
// ...
app.UseSwagger(); // publishes /swagger/v1/swagger.json

app.UseFolio(options =>
{
    options.SpecUrl = "/swagger/v1/swagger.json";
});
```

### NSwag or a static file

Same idea — point `SpecUrl` at whatever URL serves your OpenAPI JSON.

## What you get

Open `/folio` (or your configured `RoutePrefix`):

- Endpoint list and model schema catalog, generated from the spec.
- A type-aware request builder for parameters and request bodies.
- In-browser request execution, with generated code snippets (cURL, JavaScript, Python, C#, Go, PowerShell).
- Environment support (switch base URLs without editing anything).
- Authorization against the spec's declared security schemes (`apiKey`, HTTP Bearer/Basic).
- Dark mode, instant search, saved examples, shareable deep links.

## `FolioOptions` reference

| Property              | Default               | Description                                                                 |
|------------------------|------------------------|-------------------------------------------------------------------------------|
| `RoutePrefix`          | `"folio"`             | Path the UI is served under (no leading/trailing slashes).                   |
| `SpecUrl`              | `"/openapi/v1.json"`  | URL of the OpenAPI document — required for a real project.                   |
| `Title`                | `null`                | Page/header title. Falls back to the spec's `info.title` if not set.         |
| `AuthorizationPolicy`  | `null`                | Name of an ASP.NET Core authorization policy the UI is gated behind. See [Authorization](Authorization). |
| `LogoutUrl`            | `null`                | Shows a "Log out" button in the header, pointing here. Hidden if unset.      |

## How it works

The UI (HTML/CSS/JS) is embedded into the package assembly as embedded resources and served through the standard `StaticFileMiddleware` on top of a `ManifestEmbeddedFileProvider` — with proper `ETag`/`Last-Modified`/conditional requests, not hand-rolled file serving. `index.html` is served by a small dedicated handler that injects configuration (`SpecUrl`, `Title`, ...) into a `<script>` tag on the fly before the rest of the scripts load — the UI itself hardcodes nothing and works with whatever OpenAPI document you point it at.

Fully offline: fonts, Tailwind CSS, marked.js, and flatpickr are all bundled locally and embedded into the package assembly — zero external requests, both at build time and in the user's browser.
