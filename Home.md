# Imp developer guide

Imp (“In Memory Pages”) is a lightweight ASP.NET Core page framework. It maps request paths to .NET classes, creates page objects through dependency injection, binds query-string values to page properties, and renders either direct responses or XML-based templates embedded in the application assembly.

Embedded templates are compiled once and cached in memory. Imp is useful when you want class-based routing and a deliberately small rendering model without adopting MVC, Razor Pages, or a client-side framework.

## Start here

1. [Getting started](Getting-Started) — install Imp and render a page.
2. [Architecture and request lifecycle](Architecture-and-Request-Lifecycle) — understand where Imp belongs in ASP.NET Core.
3. [Routing and page classes](Routing-and-Page-Classes) — map URLs and query strings to C#.
4. [Embedded templates and layouts](Embedded-Templates-and-Layouts) — keep markup in cached assembly resources.
5. Run the [Todo sample](Todo-Sample) for a complete application.

## Build with Imp

| Goal | Guide |
| --- | --- |
| Write HTML directly from a class | [Pages and direct rendering](Pages-and-Direct-Rendering) |
| Compose layouts and page templates | [Embedded templates and layouts](Embedded-Templates-and-Layouts) |
| Insert runtime values and repeat items | [Dynamic content, constants, and loops](Dynamic-Content-Constants-and-Loops) |
| Process forms safely | [Forms, postbacks, and antiforgery](Forms-Postbacks-and-Antiforgery) |
| Inject application services | [Dependency injection and lifetimes](Dependency-Injection-and-Lifetimes) |
| Protect selected pages | [Authentication and secure pages](Authentication-and-Secure-Pages) |
| Route database-backed permalinks | [Routing and page classes](Routing-and-Page-Classes#custom-fallback-routes) |
| Rewrite static asset URLs | [Static assets and CDN paths](Static-Assets-and-CDN-Paths) |
| Diagnose rendering failures | [Troubleshooting](Troubleshooting) |

## Packages and source

- [`KitchenPC.Imp`](https://www.nuget.org/packages/KitchenPC.Imp) supports the actively maintained .NET 8 and .NET 10 LTS releases.
- The maintained [Imp repository](https://github.com/KitchenPC/Imp) contains the library, unit tests, and sample application.
- The [Todo sample](https://github.com/KitchenPC/Imp/tree/main/Samples/TodoApp) targets .NET 10 and uses a direct project reference.
- Imp is available under the [MIT License](https://github.com/KitchenPC/Imp/blob/main/LICENSE).

## Reference

- [Configuration reference](Configuration-Reference)
- [API quick reference](API-Quick-Reference)
- [Testing and diagnostics](Testing-and-Diagnostics)
- [Build, package, and contribute](Build-Package-and-Contribute)
- [Upgrade to Imp 0.2](Upgrade-to-Imp-0.2)

## New in 0.3.0

[Response header attributes](Response-Headers) declare static page headers and
support custom inherited policies with request-scoped dependency injection.
