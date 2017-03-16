This next part is to set up the server. The server will send the menu and other information to the client.

#Server
## Prerequisites (Any of the below)
* Visual Studio 2017 with the .net core options installed.
* Visual Studio 2015 with + .net Core (https://www.microsoft.com/net/core#windowsvs2015)
* Visual Studio Mac
* Visual Studio Code + .net Core (https://www.microsoft.com/net/core#windowscmd)

This guide is being written for Visual Studio 2015 and 2017.

We are going to be hosting this on Azure so you need an account there. With Visual Studio developer essentials you can get $25 of free Azure credits each month for a year. This project will only use $5 of that per month.

## Getting Started
If you haven't done the previous tutorial, clone the repository now.

First thing is to create a new project

![](https://github.com/umnug/RestaurantApp/raw/master/Images/2017%20New%20Project.png)

![](https://github.com/umnug/RestaurantApp/raw/master/Images/2017%20Asp%20Setup.png)

## First Run
There are two different ways this can be run. One is directly with Kestrel, the new HTTP server. The other is IIS. IIS will cause issues allowing remote connections connect without some inconvenient workarounds. 

![](https://github.com/umnug/RestaurantApp/raw/master/Images/Switch%20to%20Kestral.png)

Running this will bring up a page that returns `["value1","value2"]`. This is valid json and comes from the Values Controller. Take note of the port that is used, it will be needed when the client is setup.

## Menu controller
The next thing is to add the menu controller. Add a new class in the Controllers called Menu Controller.
```   // This will become "/api/Menu" from reflection.
    [Route("api/[controller]")]
    public class MenuController : Controller
    {
        readonly IMenuItemsService menuItemService;

        public MenuController(IMenuItemsService menuItemService)
        {
            this.menuItemService = menuItemService;
        }
        
        [HttpGet]
        public async Task<IEnumerable<MenuItem>> Get()
        {
            return await menuItemService.GetMenuItems();
        }

        // This is so we can populate some data
        [HttpPost]
        public async Task<IEnumerable<MenuItem>> Post([FromBody] List<MenuItem> items)
        {
            return await menuItemService.SaveMenuItems(items);
        }
    }
```

## Menu Service
```
interface IMenuItemsService
{
    List<MenuItem> GetMenuItems();
}
```

```
    public class MenuItemsService : IMenuItemsService
    {
        readonly RestaurantContext context;

        public MenuItemsService(RestaurantContext context)
        {
            this.context = context;
        }
        
        public async Task<List<MenuItem>> GetMenuItems()
        {
            return await context.MenuItems.ToListAsync();
        }

        public async Task<List<MenuItem>> SaveMenuItems(List<MenuItem> items)
        {
            context.AddRange(items);

            await context.SaveChangesAsync();

            return items;
        }
    }
```

## Add Entity Framework
Nuget:
* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools

### Set up the DataContext

### Update the Service to use Entity Framework
```
    public class MenuItemsService : IMenuItemsService
    {
        readonly RestaurantContext context;

        public MenuItemsService(RestaurantContext context)
        {
            this.context = context;
        }
        
        public async Task<List<MenuItem>> GetMenuItems()
        {
            return await context.MenuItems.ToListAsync();
        }

        public async Task<List<MenuItem>> SaveMenuItems(List<MenuItem> items)
        {
            context.AddRange(items);

            await context.SaveChangesAsync();

            return items;
        }
    }
```

# Client
Nuget:
* Refit 2.4.1 (The version is important. Refit 3 is dependant on .netstandard which we aren't using here)

## IApiDefs
```
    interface IApiDefs
    {
        [Get("/api/menu")]
        Task<List<MenuItem>> GetMenuItems();
    }
```



## IApiService
```
    public interface IApiService
    {
        Task<List<MenuItem>> GetMenuItems();
    }
```

## ApiService
```
    public class ApiService : IApiService
    {
        IApiDefs api;

        public ApiService()
        {
            var client = new HttpClient
            {
                BaseAddress = new Uri("http://10.0.2.2:8915") // Android loopback
                //BaseAddress = new Uri("http://localhost:8915") // UWP Friendly
            };

            api = RestService.For<IApiDefs>(client);
        }

        public async Task<List<MenuItem>> GetMenuItems()
        {
            return await api.GetMenuItems();
        }
    }
```

## Register IOC
App.xaml.cs constructor
```
FreshIOC.Container.Register<IApiService, ApiService>();
```

## MenuPageModel
```
    class MenuPageModel : FreshBasePageModel
    {
        readonly IApiService apiService;

        public List<MenuItem> MenuItems { get; set; }

        public MenuPageModel(IApiService apiService)
        {
            this.apiService = apiService;
        }

        public async override void Init(object initData)
        {
            base.Init(initData);

            MenuItems = await apiService.GetMenuItems();
        }
    }
```

# Publish To Azure
Login to portal.azure.com
Create a SQL database
![](https://raw.githubusercontent.com/umnug/RestaurantApp/master/Images/SetupSql.png)
![](https://raw.githubusercontent.com/umnug/RestaurantApp/master/Images/Show%20Connection%20String.png)

## AppSettings.json
Add The connection String
```
  "ConnectionStrings": {
    "RestaurantConnectionString": "Server=(localdb)\\mssqllocaldb;Database=RestaurantApp;Trusted_Connection=True;"
  }
```

## Configuration
Add The Data Context
```
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();

            services.AddTransient<IMenuItemsService, MenuItemsService>();

            services.AddDbContext<RestaurantContext>(options => options.UseSqlServer(Configuration.GetConnectionString("RestaurantConnectionString")));
        }
```
Add the migration

```
In the configure menthod of startup add to get the migration to run automatically when saved.
```
            using (var scope = app.ApplicationServices.GetRequiredService<IServiceScopeFactory>().CreateScope())
            {
                scope.ServiceProvider.GetService<RestaurantContext>().Database.Migrate();
            }
```
Publish
![](https://raw.githubusercontent.com/umnug/RestaurantApp/master/Images/Publish%20Menu.png)
![](https://raw.githubusercontent.com/umnug/RestaurantApp/master/Images/Publish%20with%20database.png)
![](https://raw.githubusercontent.com/umnug/RestaurantApp/master/Images/Publish%20Button.png)

## Update Client Urls
Back in the Api Service, Update the base address to match where it was published on Azure

# Extra Credit
Add telemetry with Azure Application Insights
Add pull to refresh
Add Polly to retry if the request fails