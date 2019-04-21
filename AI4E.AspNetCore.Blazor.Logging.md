# AI4E.AspNetCore.Blazor.Logging
AI4E.AspNetCore.Blazor.Logging contains a console logger for client-side blazor projects. 

Install the nuget package via the Visual studio GUI or 
```
Install-Package AI4E.AspNetCore.Blazor.Logging
```

To enable the logger, add it to the logging builder in the *client-side* `ConfigureServices` method of the `Startup` class.

```
public void ConfigureServices(IServiceCollection services)
{
   services.AddLogging(builder =>
   {
      builder.AddBrowserConsole();
      builder.SetMinimumLevel(LogLevel.Trace);
   });
}
```