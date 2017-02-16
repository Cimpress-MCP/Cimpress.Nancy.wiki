**Note:** As of 2/16/17, the Cimpress.Nancy.Swagger packaged has not yet been pushed to NuGet.

[Swagger](http://swagger.io/) is a framework that allows you to document and test your APIs. With Cimpress.Nancy, we have created a project that will easily allow you to document you APIs and view them on a [Swagger-UI](http://swagger.io/swagger-ui/) page. This is thanks to another open source project: [Nancy.Swagger](https://github.com/yahehe/Nancy.Swagger).

## Set Up

To get started, you will first want to include Cimpress.Nancy.Swagger in your project. You can install it via the package manager:

    Install-Package Cimpress.Nancy.Swagger -Pre

or check the 'prerelease' option on the NuGet GUI.

As mentioned in the Getting Started document, you will also want to make sure you reference the Nancy package directly in your project.

Assuming your project was already functional, you should now be ready to start creating your Swagger documentation.

## Documenting Your API

The process of documenting your API is described on this [Nancy.Swagger wiki page](https://github.com/yahehe/Nancy.Swagger/wiki/Nancy.Swagger-for-Nancy-v2) or in the [Nancy.Swagger samples](https://github.com/yahehe/Nancy.Swagger/tree/master/samples).