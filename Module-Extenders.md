IVersionModuleExtender is the interface used to add to the before and after pipelines of any module extending VersionModule.
When a VersionModule class is instantiated, it will call the registered [[IComponentManager|IComponentManager]] to receive all of the IVersionModuleExtenders registered, (they will be automatically registered in any dll that directly references Nancy), and add two functions two the pipelines: one to be called before the module and the other to be called after the module.


    foreach (var extender in componentManager.GetModuleExtenders())
    {
        Before.AddItemToEndOfPipeline(extender.Before);
        After.AddItemToEndOfPipeline(extender.After);
    }

The order of these modules will be arranged by the 'Priority' property that is required by the interface, as shown here in the ComponentManager:  

    _moduleExtenders = moduleExtenders.OrderBy(x => x.Priority).ToList();

For example, you would want an authorization extender to have a low value, so that it will be called before anything requiring privileges, but you would want logging to have a higher value, so that you would log the request after every other extender had executed its actions. ('Priority' should probably be renamed 'Order').

The sub-projects, like Cimpress.Nancy.Security, use IVersionModuleExtender to add authorization and authentication to the module's pipelines automatically. 

You can also create your own by simply implementing the interface, as demonstrated here: 

    public class DemoModuleExtender : IVersionModuleExtender
    {
        public DemoModuleExtender () 
        {
            Priority = 0; //Replace to have this extender executed at a different position in the pipeline
        }

        public void After(NancyContext context)
        {
            //Does something after the module
        }

        public Response Before(NancyContext context)
        {
            //Does something before the module
            //Returning a response here will cause the module not to be called
            //Return null to continue down the pipeline
        }

        public int Priority { get; }
    }