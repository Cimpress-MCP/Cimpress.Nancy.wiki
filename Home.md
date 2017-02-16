Welcome to the Cimpress.Nancy wiki!

Cimpress.Nancy is a set of libraries leveraging the Nancy framework to simplify writing new (or existing) Nancy microservices by providing tools to handle tasks such as logging, authentication, authorization, documentation, and deployment.

This wiki is currently under construction; if you have any questions please contact the owner of this repo, Ciaran Downey, at cdowney@cimpress.com.

Before getting started, make sure to check out the [official NancyFx documentation](https://github.com/NancyFx/Nancy/wiki/Documentation), as this library is purely supplemental.

### Getting Started
Once you are ready to get started, checkout the [[Getting Started page|Getting-Started]]. This guide will walk you through creating a new project that uses Cimpress.Nancy.

### Components of Cimpress.Nancy
Cimpress.Nancy is primarily designed as a wrapper around Nancy to provide additional features that will be useful for different microservices. This includes creating a configuration object that can be easily injected into Nancy Modules, as well as interfaces that easily let you extend Nancy Modules and Bootstrappers. 

Here are a few of the interfaces and components defined in Cimpress.Nancy:

* [[IConfiguration|IConfiguration]]: For loading a configuration object and injecting it into other components
* [[IBootstrapExtender|Bootstrapper-Extenders]]: For extending the NancyServiceBootstrapper, to add to the before, after, and error pipelines of requests.
* [[IVersionModuleExtender|Module-Extenders]]: For extending Version Modules, to add to the before and after pipelines of modules extending VersionModule.
* [[INancyLogger|Logging]]: This provides a generic interface for logging, where you can register your own or use the built-in logger in Cimpress.Nancy.Logging. This interface is defined so the Cimpress.Nancy sub-projects can use the logger, without knowing the specifications.
* [[IComponentManager|IComponentManager]]: This is the interface that provides the IVersionModuleExtender and IBootstrapExtender to other components. This interface can be implemented to change the default behavior of the extenders.

### Optional Cimpress.Nancy Projects
While Cimpress.Nancy is designed mostly as a wrapper, the sub-projects add the code that enhance your microservices. The projects use the components defined in Cimpress.Nancy to extend the functionality to include things like Authentication, Authorization, Logging, and API Documentation. These projects are loaded optionally through separate packages from NuGet and, (for most cases), are ready to go as soon as you include them, (and maybe pass some parameters to IConfiguration).
These are the current projects that we provide:

* [[Cimpress.Nancy.Logging|Logging]]: Adds an IBootstrapperExtender that logs request, response, and error information. This currently uses a log4Net logging tool that publishes to SumoLogic, but this Logger can be replaced.
* [[Cimpress.Nancy.Security|Security]]: Adds extenders that check authentication information on all requests, and provides basic authorization on modules extending VersionModule. By default this will use an 0Auth2 validator, test with Auth0, but this can be replaced.
* [[Cimpress.Nancy.Swagger|Swagger]]: This adds Nancy.Swagger to your microservice, which enables you to describe all of the routes in your moduldes, and it provides a configurable endpoint to view your API Documentation.