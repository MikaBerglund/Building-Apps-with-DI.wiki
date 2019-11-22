Abstracts Library
=================

This is a .NET Standard 2.0 class library that we use to define interfaces for our services that we use in the other applications. Having the interfaces defines in separate assemblies follows the same principles that many of Microsoft's libraries used for Dependency Injection use themselves, like [`Microsoft.Extensions.DependencyInjection.Abstractions`](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection.Abstractions) and [`Microsoft.Extensions.Configuration.Abstractions`](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Abstractions) for instance.

One of the benefits of having just the interfaces in a separate assembly is that we can minimize the dependencies that the assembly has, so if you want to create your own service implementations, you just have to reference the `Abstracts` library, and implement the interfaces.

The full source code is available in the [code repository](https://github.com/MikaBerglund/Building-Apps-with-DI/tree/master/Abstracts) that this Wiki is associated with.