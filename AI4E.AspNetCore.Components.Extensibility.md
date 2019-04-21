The project provides extensions and utilities for Asp.Net Core Razor component based projects to be split into modules/plugins. It implements a custom router that is able to update its route table when the set of installed modules change. Additionally there is a concept called view extensions that can extend existing components with additional content, for example to render nav-menu entries or extend the edit form for an entity in a modular (microservice oriented) way.

# Module installation
The project does *NOT* implement the installation of modules/plugins. You can use the `AI4E.AspNetCore.Modularity` package for this. It can be found [here](https://github.com/AI4E/AI4E/tree/master/src/AI4E.AspNetCore.Components.Modularity).  

| ⚠️ The `AI4E.AspNetCore.Components.Modularity` project is in active development currently and is not ready for production use.|
| --- |

To implement your own module loader you can base on the `PluginManager` type in the sample project.  

| ⚠️ The `PluginManager` can be used for server-side blazor projects only.|
| --- |

# Installation
Install the nuget package via the Visual studio GUI or  
```
Install-Package AI4E.AspNetCore.Components.Extensibility
```

## Integration in the module host
Replace the default router with the `ModularRouter` in the `App.razor` file.  

```
@using AI4E.AspNetCore.Components.Routing
<ModularRouter />
```

To make available the modular capabilities of the project, add an instance of the `IAssemblySource` interface to the service collection in the `ConfigureServices` method of the `Startup` class.

```
public void ConfigureServices(IServiceCollection services)
{
   services.AddSingleton<IAssemblySource, YourAssemblySourceImplementation >();
}
```

A default implementation of the `IAssemblySource` interface can be found on the [sample project](https://github.com/AI4E/AI4E.AspNetCore.Components.Extensions/blob/master/samples/Routing.ModularRouterSample/Routing.ModularRouterSample/Services/AssemblyManager.cs).

# View extensions
A view extension consists of three parts.
* A view extension definition that is a name for the view extension
* A view extension implementation
* A view extension placeholder that defines the place the view extensions are rendered

In order that the view extension is detected, the assembly that implements the view extension implementation has to be part of the collection of assemblies returned from the `IAssemblySource.Assemblies` property.

## View extension definition
A view extension definition is an interface that provides a name for the view extension. The interface should inherit the `AI4E.AspNetCore.Components.Extensibility.IViewExtensionDefinition` interface. To be accessible for both, the implementation and the place it is rendered, it should be placed in a shared project.  

A view extension definition looks like in the following snippet.
```
public interface IMenuViewExtensionDefinition : IViewExtensionDefinition { }
```

To pass data from the placeholder to the implementation, the definition can implement the generic `AI4E.AspNetCore.Components.Extensibility.IViewExtensionDefinition<TContext>` interface instead.

This looks like:
```
public interface IIndexPageViewExtensionDefinition 
   : IViewExtensionDefinition<IndexPageViewExtensionContext> { }

public sealed class IndexPageViewExtensionContext
{
   public string Message { get; set; }
   public int Number { get; set; }
}
```

## View extension implementation
To implement a view extension, the component should implement the view definition interface, like in the following snippet.  

```
@implements IMenuViewExtensionDefinition
<li class="nav-item px-3">
    <NavLink class="nav-link" href="plugin" Match="NavLinkMatch.All">
        <span class="oi oi-home" aria-hidden="true"></span> PluginPage
    </NavLink>
</li>
```

If the view extension definition includes a context, the implementation should define a parameter property with a matching type.

```
@implements IIndexPageViewExtensionDefinition
@functions {
    [Parameter] private IndexPageViewExtensionContext Context { get; set; }
}

<div>
    <h2>View extension rendered by the plugin!</h2>

    @if (Context != null)
    {
        <div>
            Passed view extension context:
        </div>
        <div>
            Message is: @Context.Message
        </div>
        <div>
            Number is: @Context.Number
        </div>
    }
    else
    {
        <div>View extension context is not present.</div>
    }
</div>
```
## View extension placeholder
To render all view extensions of a type, place a `AI4E.AspNetCore.Components.Extensibility.ViewExtensionPlaceholder<TViewExtension>` component at the place in the markup where the view extensions shall be rendered and specify the view extension defintion as generic parameter.

```
<ViewExtensionPlaceholder TViewExtension="IMenuViewExtensionDefinition"/>
```

To pass a context to the view extension, use the Context parameter of the `ViewExtensionPlaceholder` type.

```
@functions{
    private IndexPageViewExtensionContext ViewExtensionContext { get; } 
       = new IndexPageViewExtensionContext();
}
<ViewExtensionPlaceholder 
   TViewExtension="IIndexPageViewExtensionDefinition" 
   Context="ViewExtensionContext" />
```