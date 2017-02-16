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
 The rest of this section will walk you through the [Cimpress.Nancy.Swagger.Demo](https://github.com/Cimpress-MCP/Cimpress.Nancy/tree/master/demos/Cimpress.Nancy.Swagger.Demo) project.

The first thing you will want to do is set the 'info' for your API, which can be done in your implementation of the 'NancyServiceBootstrapper'.

    public DemoNancyServiceBootstrapper() : base()
    {
        SwaggerMetadataProvider.SetInfo("Cimpress.Nancy.Swagger.Demo", "v0", "A test swagger document");
    }

You can also set the contact information and security schemes for your API as well. (See the Nancy.Swagger examples for more information)

In order for Nancy.Swagger to create a Swagger document, you will need to create at least one route with metadata information. Let's start off by creating a VersionModule, (you can also use the base NancyModule), with one simple route: 

    public class DemoModule : VersionModule
    {
        public DemoModule(IComponentManager componentManager) : base(string.Empty, "/demo", componentManager)
        {
            Get("/", _ => HttpStatusCode.OK, null, "Demo");
        }
    }

Now we can document that "Demo" route using a MetadataModule. (Feel free to also use [Nancy.Swagger.Annotations](https://github.com/yahehe/Nancy.Swagger/wiki/Nancy.Swagger-for-Nancy-v2#describing-using-nancyswaggerannotations), which allows you to document your routes via attributes in your Module).

    public class DemoMetadataModule : SwaggerMetadataModule
    {
        public DemoMetadataModule(ISwaggerModelCatalog modelCatalog, ISwaggerTagCatalog tagCatalog) : base(modelCatalog, tagCatalog)
        {
            RouteDescriber.DescribeRoute("Demo", string.Empty, string.Empty, new []
            {
                new HttpResponseMetadata {Code = 200, Message = "OK"}, 
            }, null);
        }
    }

Now you should be able to view your Swagger Doc on a Swagger-UI page! Start up your project and hit the following route `/swagger/`. (The demo project should automatically do this for you).
You will be redirected to [Swagger-UI Petstore](http://petstore.swagger.io/), but with your API being shown.

## Additional Configuration

Cimpress.Nancy.Swagger has created several parameters that can be passed to the IConfiguration object's OptionalParameters dictionary. 

How you set these values depends on how you load your [[IConfiguration Object|IConfiguration]], but the Swagger demo does it directly in the NancyServiceBootstrapper: 

    protected override void ApplicationStartup(TinyIoCContainer container, IPipelines pipelines)
    {
        IConfiguration configuration = new Configuration();
        configuration.OptionalParameters = new Dictionary<string, string>
        {
            [SwaggerModule.SwaggerUiEndpointUrlKey] = "/swagger-ui/"
        };
        container.Register(configuration);
        base.ApplicationStartup(container, pipelines);
    }

These are the following parameters you can currently set: 
- `SwaggerUiEndpointUrl`: This sets the path that the user will enter to view the Swagger-UI page. By default, the value is `/swagger/`, but you can change it to anything, such as `/swagger-ui/` or `/APIs/View/`.
- `SwaggerUiRedirectUrl`: This sets the redirect URL that the Swagger Module will redirect the user to when they navigate to the `SwaggerUiEndpointUrl`. By default, this is set to `http://petstore.swagger.io/?url=http://{host}:{port}/api-docs`, which will redirect you to the Swagger-UI Petstore and load the Swagger document for the host and port of your server. This setting allows you to create your own Swagger-UI page, if you'd prefer to host your own. You can do relative URLs such as `/swagger-views/`, but remember to have the Swagger-UI files served at this location by your hosting framework and/or Nancy.