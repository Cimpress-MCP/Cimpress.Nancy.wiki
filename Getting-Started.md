# Getting up and running
***

## Create a new .Net project
Start by creating a new .Net project, ideally with the templates provided by Visual Studio (or copy one of our demo projects). If you're targetting .Net Standard or .Net Core then make sure you download and install the applicable framework SDKs first (we currently support .Net Framework 4.5.2+, .Net Standard 1.6+, and .Net Core 1.0.1).
Once that's done, add Cimpress.Nancy as a dependency for your library/program. We're in pre-release so you'll need to run

    Install-Package Cimpress.Nancy -Pre

or check the 'prerelease' option on the NuGet GUI.

You will also want to create a direct reference to Nancy, (even if your package manager automatically handles the dependency when downloading our package). This will solve a dependency injection issue if you decide to implement one of our interfaces.

    Install-Package Nancy -Pre

## Wire up Kestrel, Owin and Nancy
Presuming you used a template, you should see two files generated for you, `Startup.cs` and `Program.cs`. Alternatively, you can follow the directions for hosting with the Nancy.Hosting.* packages, though this might not work for every framework (e.g. as of this writing there is not .Net Core compatible version of Nancy.Hosting.*).

Make sure Program.cs implements the Configure method like so:

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        app.UseOwin(x => x.UseNancy());
    }

Make sure Startup.cs implements the Main method like so:

    public static void Main(string[] args)
    {
        var host = new WebHostBuilder()
            .UseKestrel()
            .UseContentRoot(Directory.GetCurrentDirectory())
            .UseIISIntegration()
            .UseStartup<Startup>()
            .Build();
         host.Run();
    }

## Setup the Bootstrapper
With the previous steps done, create a new `Bootstrapper.cs` class that inherits from `NancyServiceBootstrapper`. 
You should now be able to run your new service; hit the /Ping endpoint to get a 200 response to verify everything is working as expected.