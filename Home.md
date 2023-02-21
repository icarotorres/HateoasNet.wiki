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

## Implementation

## Integration

## Discovery from assemblies

# IHateoas Abstraction usage

## Default interface

## Custom generic interface
### Implementation
### Integration
### Custom IHateoas<T> Abstraction usage
