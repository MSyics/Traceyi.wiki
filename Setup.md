Setup Console Application

```csharp
class Program
{
    public void Main()
    {
        Traceable.Add("mysettings.json");
        Tracer = Traceable.Get()

        Tracer.Infomation("message");

        Tracer.Shutdown();
    }

    Tracer Tracer { get; };
}
```

ConfigureLogging

```csharp
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .ConfigureLogging((context, builder) =>
        {
            builder.ClearProviders();
            builder.AddTraceyi(context.Configuration);
        })
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
        });
```

Setup Web Application

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;

        Traceable.Add(Configuration);
    }

    public IConfiguration Configuration { get; }

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, IApplicationLifetime applicationLifetime)
    {
        applicationLifetime.ApplicationStopping.Register(() =>
        {
            Traceable.Shutdown();
        });

        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.UseMvc();
    }
}
```

Setup class

```csharp
class MyClass
{
    Tracer Tracer { get; } = Traceable.Get();

    public void Method()
    {
        using(Tracer.Scope())
        {
            Tracer.Infomation("message");
        }
    }
}
```