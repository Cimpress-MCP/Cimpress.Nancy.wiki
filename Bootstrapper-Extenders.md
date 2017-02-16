IBootstrapperExtender is the interface used to add to the before and after pipelines of any bootstrapper extending NancyServiceBootstrapper.
When a NancyServiceBootstrapper class is instantiated, it will call the registered [[IComponentManager|IComponentManager]] to receive all of the IBootstrapperExtenders registered, (they will be automatically registered in any dll that directly references Nancy), and add three functions to the pipelines: one to be called before each request, one to be called after each request, and one to be called after an error has occured. There is also a `Initialize` function that is called during the bootstrapper's `ApplicationStartup`.

    foreach (var extender in _componentManager.GetBootstrapperExtenders())
    {
        extender.Initialize(this, container);
    }

The order of these extenders will be arranged by the 'Priority' property that is required by the interface, as shown here in the ComponentManager:  

    _moduleExtenders = moduleExtenders.OrderBy(x => x.Priority).ToList();

For example, you would want an authorization extender to have a low value, so that it will be called before anything requiring privileges, but you would want logging to have a higher value, so that you would log the request after every other extender had executed its actions.

The sub-projects, like Cimpress.Nancy.Logging, use IBootstrapperExtender to add logging of requests and responses.

You can also create your own by simply implementing the interface, as demonstrated here: 

    public class AuthorizationBootstrapperExtender : IBootstrapperExtender
    {
        public AuthorizationBootstrapperExtender()
        {
            Priority = 0;//Replace to have this extender executed at a different position in the pipeline
        }

        public void Initialize(NancyServiceBootstrapper bootstrapper, TinyIoCContainer container)
        {
            //Allows you to configure your extender at start up.
        }

        public void OnAfterRequest(NancyContext context, IDictionary<string, object> logData)
        {
            //Does something after a request
        }

        public Response OnBeforeRequest(NancyContext context, IDictionary<string, object> logData)
        {
            //Does something before a request
            //Returning a response here will cause the pipeline to finish after all the IBootstrapperExtenders have been called.
            //The reason the extenders are not stopped after this, is so that you can still log the request if it's last in your extenders.
            //Return null to continue down the pipeline
        }

        public void OnError(NancyContext context, Exception ex, Response newResponse, IDictionary<string, object> logData)
        {
            //Does something when an error occurs
        }

        public int Priority { get; }
    }

As you should notice above, there is a logData dictionary being passed through the extenders. This is so you can pass information from one extender to the next, which might be helpful for logging a request.
For example, the Security package will add user information to the logData, which can then be part of the logged message in the Logging package.
If you want to pass information that should not be logged, you can pass it as part of the context.