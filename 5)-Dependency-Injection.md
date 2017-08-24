Testing is one of the most important things any developer can contribute to a project. RestWell was written with testing in mind and is why it's designed to be injectable, which is pretty awesome considering Dependency Injection is THE BOMB!

The heart of RestWell is made up of two interfaces:
1. IProxyConfiguration
1. IProxy

Each of these interfaces has a respective implementation:
1. ProxyConfiguration
1. Proxy

The ProxyConfiguration class exists to extend configurable options to you. For example, the ProxyConfiguration allows you to insert your own delegating handlers into the request pipeline to customize the flow of your requests (e.g. log a request before sending it).

The Proxy class is where the magic lives and what you will be most concerned with. This is the class which will invoke all of your requests for you and return you a ProxyResponse.

Since both classes have a respective interface, you can inject them!
 (Example is ASP.NET Core 2.0 Dependency Injection).

Here's how you can inject the Proxy

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.UseMvc();
    }

    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();

        var proxyConfiguration = new ProxyConfiguration();
        var proxy = new Proxy(proxyConfiguration);

        // It's recommended to add the Proxy as a singleton
        services.AddSingleton<IProxy>(proxy);
    }

    #endregion Public Methods
}

public class MyController : Controller
{
    private IProxy proxy;

    public MyController(IProxy proxy)
    {
        this.proxy = proxy;
    }

    public async Task<IActionResult> SomeControllerMethod()
    {
        var proxyRequest = // Create the request

        var proxyResponse = await this.proxy.InvokeAsync(proxyRequest);

        if(proxyResponse.IsSuccessfulStatusCode)
        {
            // Do something with the proxyResponse.ResponseDto
        }
    }
}
```

If injecting the proxy isn't your thing and you'd rather inject the config and new up the Proxy each time yourself...

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.UseMvc();
    }

    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();

        var proxyConfiguration = new ProxyConfiguration();
        services.AddSingleton<IProxyConfiguration>(proxyConfiguration);
    }

    #endregion Public Methods
}

public class MyController : Controller
{
    private IProxyConfiguration proxyConfiguration;

    public MyController(IProxyConfiguration proxyConfiguration)
    {
        this.proxyConfiguration = proxyConfiguration;
    }

    public async Task<IActionResult> SomeControllerMethod()
    {
        using(var proxy = new Proxy(this.proxyConfiguration))
        {    
            var proxyRequest = // Create the request

            var proxyResponse = await proxy.InvokeAsync(proxyRequest);

            if(proxyResponse.IsSuccessfulStatusCode)
            {
                // Do something with the proxyResponse.ResponseDto
            }
        }
    }
}
```