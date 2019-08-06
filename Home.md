Building Applications with Dependency Injection
===============================================

ASP.NET Core applications are by default [wired up with Dependency Injection](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) (DI), where you can add your own services and use them for instance in controller classes. But what if you want to use DI in other types of applications, and maybe use your custom services across your ASP.NET Core web application as well as other systems you are working on.

This tutorial shows how you can build different kinds of applications and reuse services across all of these.


Building Blocks
---------------

The [code repository](https://github.com/MikaBerglund/Building-Apps-with-DI) for this tutorial contains the following applications and libraries.

- [`Abstracts`](Abstracts) (.NET Standard)
- [`CommonServices`](CommonServices) (.NET Standard)
- [`WebApp`](WebApp) (ASP.NET Core)
- [`ConsoleApp`](ConsoleApp) (.NET Core)
- [`WindowsService`](WindowsService) (.NET Framework)

> Please not that this tutorial does not include an Azure Functions application, but you can easily achieve this with the help of my previous tutorials, [Azure Functions Configuration](https://github.com/MikaBerglund/Azure-Functions-Configuration/wiki) and [Azure Functions with Dependency Injection](https://github.com/MikaBerglund/Azure-Functions-with-DI).

