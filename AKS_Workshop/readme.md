# AKS Workshop

- [Module 1: Introduction](01.Intro.md)
- [Module 2: Environment setup](02.SetUp.md)
- [Module 3: Caldova Bakery application](03.AppSetUp.md)
- [Module 9: Build, push to ACR, and deploy to AKS](09.KubernetesDevOps.md)

Module 3 contains an ASP.NET Core 8.0 MVC bakery store with
SQLite by default, product administration, a cart and demo checkout. No separate
database installation is required. SQL Server remains available for Docker/AKS.
Start with the
[local setup guide](03.AppSetUp.md). Docker setup is covered in the next module;
the [application README](assets/module3/README.md) includes both options.

This is an isolated workshop demo, not a production storefront. The application
has no authentication. .NET 8 reached end of support on November 10, 2026.
Do not expose it publicly or enter real customer data.
