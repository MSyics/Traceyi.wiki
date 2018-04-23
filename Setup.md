Setup Console Application

```csharp
class Program
{
    public void Main()
    {
        Traceable.Add("mysettings.json");
        Tracer = Traceable.Get()

        Tracer.Infomation("message");
    }

    Tracer Tracer { get; };
}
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