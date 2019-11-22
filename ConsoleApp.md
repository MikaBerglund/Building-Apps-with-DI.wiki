ConsoleApp Application
======================

This is a standard .NET Core Console Application that uses Dependency Injection to read configuration information from the [`local.settings.json`](https://github.com/MikaBerglund/Building-Apps-with-DI/blob/master/ConsoleApp/local.settings.json) configuration file.


Dependencies
------------

You need quite a few packages to wire things up. I've deliberately built the console application this way so that you get a better overview of how things are wired together.

The [`Abstracts`](Abstracts) and [`CommonServices`](CommonServices) dependencies just represent services that the console app would need to use, and read in the configuration for these services from a `JSON` settings file.

The console application needs the following extensions.

- [`Microsoft.Extensions.Configuration`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration) - Exposes configuration specific implementations such as [ConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbuilder) and [ConfigurationProvider](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationprovider).
- [`Microsoft.Extensions.Configuration.Abstractions`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Abstractions) - Exposes interfaces and extension methods for `Microsoft.Extensions.Configuration`.
- [`Microsoft.Extensions.Configuration.Binder`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Binder) - Exposes functionality that allows you to bind generic configuration types to types that match your configuration settings data structure.
- [`Microsoft.Extensions.Configuration.FileExtensions`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.FileExtensions) - Exposes extension methods to types in `Microsoft.Extensions.Configuration` that allow you to work with files and folders.
- [`Microsoft.Extensions.Configuration.Json`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json) - Exposes extension methods that allow you to work specifically with JSON configuration files.
- [`Microsoft.Extensions.DependencyInjection`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection) - Exposes types and implementations that support Dependency Injection.
- [`Microsoft.Extensions.DependencyInjection.Abstractions`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection.Abstractions) - Exposes extension methods, utilities and interfaces that support the functionality in `Microsoft.Extensions.DependencyInjection`


Wiring it all up
----------------

When you have the proper dependencies configured, it is pretty easy to write your console app to leverage Dependency Injection for both configuration settings as well as services that themselves depend on configuration settings.

This can best be viewed directly in the code of [`Program.cs`](https://github.com/MikaBerglund/Building-Apps-with-DI/blob/master/ConsoleApp/Program.cs)


Disclaimer
----------

The purpose of the console app is purely to demonstrate how you can use Dependency Injection in a console application and use your own services that depend on other services.