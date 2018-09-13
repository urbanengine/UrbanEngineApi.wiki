# References
This page outlines some links and information to keep in mind when developing in the Urban Engine API 

# Application Insights 
- Application Insights is setup in the source code to help "monitor the web application for availability, performance, and usage."
- In the **appsettings.json** file an entry exists for **ApplicationInsights** where an `InstrumentationKey` must be specified in order to log any telemetry to AppInsights for the application  

# Logging 
- The logging API supported by ASP.NET Core is a built in provider that works with a variety of logging providers. 
- Currently only `Console` and `Debug` are setup in the source code but additonal providers may be added at a later time 
- Refer to documentation at [Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-2.1) for examples and details 
- The `Logging` section of the **appsettings.json** file controls various logging related settings 
