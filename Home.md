# Inline configuration

Inside the `ConfigureHateoas` method, you can define the HATEOAS configuration for your resources. The configuration is defined by chaining `Configure` methods for each resource you want to configure.

For example, the following configuration sets up links for a Member resource:

```csharp
using HateoasNet.DependencyInjection.Core;

public void ConfigureServices(IServiceCollection services)
{
    // other registration...

    services.ConfigureHateoas(context =>
    {
        return context.Configure<List<Member>>(members =>
        {
            members.AddLink("get-members");
            members.AddLink("invite-member");
            members.AddLink("create-member");
        })

        .Configure<Member>(member =>
        {
            member.AddLink("get-member").HasRouteData(e => new { id = e.Id });
            member.AddLink("update-member").HasRouteData(e => new { id = e.Id });
        })

        .Configure<Member>(member =>
        {
            member.AddLink("get-guild")
                .HasRouteData(e => new { id = e.GuildId })
                .When(e => e.GuildId != null);

            member.AddLink("promote-member")
                .HasRouteData(e => new { id = e.Id })
                .When(e => e.GuildId != null && !e.IsGuildMaster);

            member.AddLink("demote-member")
                .HasRouteData(e => new { id = e.Id })
                .When(e => e.GuildId != null && e.IsGuildMaster);

            member.AddLink("leave-guild")
                .HasRouteData(e => new { id = e.Id })
                .When(e => e.GuildId != null);
        });
    });

    // other registrations...
}
```

In this example, the configuration sets up links for the Member resource to get, update, promote or demote a member, leave or get a guild, as well as to get all members, invite or create a member.

## Methods and Properties
Here's a brief explanation of the methods and properties used in the configuration example:

- `ConfigureHateoas`: Configures the HateoasNet package for the application.
- `Configure`: Configures the links for a resource.
- `AddLink`: Adds a new link for a resource.
- `HasRouteData`: Sets the route data

# Separated IHateoasSourceBuilders configuration
By implementing the `IHateoasSourceBuilder` interface, you can easily define links for your resources and provide a HATEOAS API for your users. You can have different implementations in separated classes to configure your resources the way you find suitable to your project organization.

## Implementation

In the example, `MemberHateoasBuilder` is a class that implements the `IHateoasSourceBuilder` interface, allowing you to define links for a `Member` resource. This will allow you to define links for a Member resource using the `AddLink`, `HasRouteData` and `When` methods:

```csharp
using HateoasNet.Abstractions;

public class MemberHateoasBuilder : IHateoasSourceBuilder<Member>
{
    public void Build(IHateoasSource<Member> resource)
    {
        resource.AddLink("get-member").HasRouteData(e => new { id = e.Id });
        resource.AddLink("update-member").HasRouteData(e => new { id = e.Id });

        resource
            .AddLink("get-guild")
            .HasRouteData(e => new { id = e.GuildId })
            .When(e => e.GuildId != null);

        resource
            .AddLink("promote-member")
            .HasRouteData(e => new { id = e.Id })
            .When(e => e.GuildId != null && !e.IsGuildMaster);

        resource
            .AddLink("demote-member")
            .HasRouteData(e => new { id = e.Id })
            .When(e => e.GuildId != null && e.IsGuildMaster);

        resource.AddLink("leave-guild")
                .HasRouteData(e => new { id = e.Id })
                .When(e => e.GuildId != null);
    }
}
```

### Methods

- `Build(IHateoasSource<Member> resource)`:
The Build method is the main method of the MemberHateoasBuilder class. It receives an instance of the IHateoasSource<Member> interface, which allows you to define links for the Member resource.
- `AddLink(string rel)`:
The AddLink method allows you to add a link to the Member resource. It receives a string parameter rel which represents the relationship of the link to the resource.
- `HasRouteData(Func<T, object> routeData)`:
The HasRouteData method allows you to specify the route data for the link. It receives a Func<T, object> parameter routeData which represents a function that returns the route data for the link.
- `When(Func<T, bool> predicate)`:
The When method allows you to specify a condition for the link to be added. It receives a Func<T, bool> parameter predicate which represents a function that returns a boolean value indicating whether the link should be added or not.

## Integration

HateoasNet provides the `IHateoasSourceBuilder<T>` interface for defining HATEOAS links for a particular resource type T. In the previous session, the `MemberHateoasBuilder` class implements `IHateoasSourceBuilder<Member>`, defining the links for a Member resource. The Build method of this interface adds the necessary links to the `IHateoasSource<Member>` object passed as an argument.

Once all `IHateoasSourceBuilder<T>` objects have been defined, the next step is to apply them to your services. The `ConfigureHateoas` method is used to configure the HATEOAS options for a service. In the example, this method is called within the `ConfigureServices` method of a `Startup.cs` file.

```csharp
using HateoasNet.DependencyInjection.Core;

public void ConfigureServices(IServiceCollection services)
{
    // other registrations...

    // setup applying map configurations from classes in separated files
    services.ConfigureHateoas(context => context
        .ApplyConfiguration(new GuildHateoasBuilder())
        .ApplyConfiguration(new ListGuildHateoasBuilder())
        .ApplyConfiguration(new MemberHateoasBuilder())
        .ApplyConfiguration(new ListMemberHateoasBuilder())
        .ApplyConfiguration(new InviteHateoasBuilder())
        .ApplyConfiguration(new InvitesHateoasBuilder()));

    // other registrations...
}
```

The `context.ApplyConfiguration` method is used to apply the `IHateoasSourceBuilder<T>` objects to the `HateoasConfigurationContext` object. This method takes an instance of the `IHateoasSourceBuilder<T>` interface and applies the links defined by it to the corresponding resource.

## Configuring HateoasNet with Assembly Discovery

HateoasNet allows you to configure the `IHateoasSourceBuilder` implementations for your resources through assembly discovery. This is useful when you have a large number of resources and builders, and you want to avoid having to manually register each of them.

To use assembly discovery, you need to call the `ConfigureFromAssembly` method on the `IHateoasContext` object inside the `ConfigureHateoas` method in the `ConfigureServices` method of your `Startup` class.

Here's an example of how to use assembly discovery:

```csharp
using HateoasNet.DependencyInjection.Core;

public void ConfigureServices(IServiceCollection services)
{
    // other registrations...

    // setup applying configurations from IHateoasSourceBuilder implementations in separated files found in a given assembly
    services.ConfigureHateoas(context => context.ConfigureFromAssembly(typeof(GuildHateoasBuilder).Assembly));

    // other registrations...
}
```

The `ConfigureFromAssembly` method takes an `Assembly` object that represents the assembly where your `IHateoasSourceBuilder` implementations are located. In the example above, we're passing in the assembly that contains the `GuildHateoasBuilder` class. HateoasNet will then scan the assembly for any classes that implement the `IHateoasSourceBuilder` interface and automatically register them.

Keep in mind that HateoasNet will only discover classes that implement the `IHateoasSourceBuilder` interface and have a default constructor. If you have builders that don't meet these criteria, you'll need to register them manually.

With this approach, you can avoid the need to manually register each `IHateoasSourceBuilder` implementation in your application like in the previous session.

# IHateoas Abstraction usage

The next examples will demonstrate how to use the `IHateoas` and `IHateoas<T>` abstractions to generate HATEOAS links in an ASP.NET Core controller.

## Default interface

Let's assume we have a `MembersController` in our application with an action that retrieves a Member by ID and returns it as JSON.
The following code snippet provides an example of how to use `IHateoas` in an ASP.NET Core Web API controller.

```csharp
using HateoasNet;
using System.Linq;
using System.Collection.Generics;

[ApiController]
[Route("[controller]")]
public class MembersController : ControllerBase
{
    private readonly IHateoas _hateoas;
    private readonly List<Member> _members;

    public MembersController(List<Member> members, IHateoas hateoas)
    {
        _hateoas = hateoas;
        _members = members;
    }

    [HttpGet("{id:guid}", Name = "get-member")]
    public IActionResult Get(Guid id)
    {
        var member = _members.SingleOrDefault(i => i.Id == id);
        var links = _hateoas.Generate(member);
        return member != null ? Ok(new { data = member, links }) : NotFound() as IActionResult;
    }
}
```
In the constructor of the `MembersController`, we inject the `IHateoas` implementation along with any other of its dependencies. Within the `Get` method, the controller first retrieves the member from the list of members based on the provided ID. If the member is found, the controller generates HATEOAS links for the member using the `Generate` method of the `IHateoas` instance taking an `object` of any type. In this case, we pass in the `Member` object retrieved from the list. Finally, the controller returns a 200 OK response along with the member data and the generated links, or a 404 Not Found response if the member is not found.

Note that the HATEOAS links generated by the `IHateoas` instance are based on the configurations defined in the `IHateoasSourceBuilder` implementations. In the previous examples, we showed how to define such configurations for different types of resources like `Member` with the `MemberHateoasBuilder`.

### Output

The generated links contain information about the available actions that can be performed on the `Member` object, along with the URLs to perform those actions. The `rel` attribute in each link represents the relationship between the current resource and the linked resource, while the `method` attribute represents the HTTP method used to access the linked resource.

## Generic Interface

The generic version of the `IHateoas` interface allows you to specify the TOutput type for resources for which you want to generate HATEOAS links. This is useful when you want to generate links expressed different than default `List<IHateoasLink>`, in this case `ImmutableDictionary<string, object>>`.

```csharp
using HateoasNet;
using System.Linq;
using System.Collections.Generic;

[ApiController]
[Route("[controller]")]
public class GuildsController : ControllerBase
{
    private readonly IHateoas<ImmutableDictionary<string, object>> _hateoas;
    private readonly List<Guild> _guilds;

    public GuildsController(List<Guild> guilds, IHateoas<ImmutableDictionary<string, object>> hateoas)
    {
        _hateoas = hateoas;
        _guilds = guilds;
    }

    [HttpGet("{id:guid}", Name = "get-guild")]
    public IActionResult Get(Guid id)
    {
        var guild = _guilds.SingleOrDefault(i => i.Id == id);
        var links = _hateoas.Generate(guild);
        return guild != null ? Ok(new { data = guild, links }) : NotFound() as IActionResult;
    }
}
```

We're using the generic version of the `IHateoas` interface to generate links for a Guild resource. We've specified the generic type as `ImmutableDictionary<string, object>` to shape the `links` property in the final output object.

The `GuildsController` constructor takes `IHateoas<ImmutableDictionary<string, object>>` and any of its dependencies as arguments. The `List<Guild>` argument is used to retrieve the requested guild by ID. If the guild is found, then generates HATEOAS links for the guild, which are returned along with the guild data in an  200 Ok response. If the guild is not found, a  404 Not Found response is returned.

### Implementation
In this code snippet, we see an implementation of the generic interface IHateoas<T> with help of `AbstractHateoas<ImmutableDictionary<string, object>>` base implementations.

```csharp
using HateoasNet;
using System.Linq;
using System.Collections.Generic;
using System.Collections.Immutable;

public class DictionaryHateoas : AbstractHateoas<ImmutableDictionary<string, object>>
{
    public DictionaryHateoas(IHateoas hateoas) : base(hateoas)
    {
    }

    protected override ImmutableDictionary<string, object> GenerateCustom(IEnumerable<HateoasLink> links)
    {
        return links.ToImmutableDictionary(x => x.Rel, x => (object)new { x.Href, x.Method });
    }
}
```

The `DictionaryHateoas` class provides the implementation of the abstract `GenerateCustom` method which generates a `ImmutableDictionary<string, object> of links with their respective href and method. This method is called by the base `AbstractHateoas<ImmutableDictionary<string, object>>` implementation of `IHateoas<ImmutableDictionary<string, object>>`. Its constructor takes an `IHateoas` root interface that knows how to generate links for any configured resource type.

### Integration

In addition to the built-in `IHateoas` interface, you can also create your own implementations of the `IHateoas<T>` interface to customize the generated HATEOAS links for specific T output types.

To register the custom `IHateoas<T>` implementations, you can use the `RegisterAllCustomHateoas` extension method on the `IServiceCollection` object. Here's an example of how to register all custom `IHateoas<T>` implementations found in the assembly that contains you `Startup` class:

```csharp
using HateoasNet.DependencyInjection.Core;

public void ConfigureServices(IServiceCollection services)
{
    // other registrations...

    // optional step to register all custom IHateoas<T> implementations in separated files found in a given assemblies
    services.RegisterAllCustomHateoas(new Assembly[] { typeof(Startup).Assembly }, ServiceLifetime.Scoped);

    // other registrations...
}
```

This code registers all custom `IHateoas<T>` implementations found in the assembly that contains the Startup class as `Scoped` services. You can replace `typeof(Startup).Assembly` with the assembly that contains your custom `IHateoas<T>` implementations.
