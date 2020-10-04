`AnyService` provides several endpoints (controllers) which provide functionality to cosume generic services like audit management, logging management, error handling etc.

The endpoints are basically `asp.net core` controllers. All controllers are located in `AnyService.Controllers` directory (and `namespace`).
In order to enable these controllers, make sure you add `services.AddControllers()` in your `Startup.ConfigureServices` method.