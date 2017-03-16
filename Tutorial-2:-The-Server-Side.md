This next part is to set up the server. The server will send the menu and other information to the client.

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

## First Run
There are two different ways this can be run. One is directly with Kestrel, the new HTTP server. The other is IIS. IIS will cause issues allowing remote connections connect without some inconvenient workarounds. 

Running this will bring up a page that returns `["value1","value2"]`. This is valid json and comes from the Values Controller.

## Menu controller
The next thing is to add the menu controller. Add a new class in the Controllers called Menu Controller.

## Menu Service
```
interface IMenuItemsService
{
    List<MenuItem> GetMenuItems();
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
## Extra Credit
Add telemetry with Azure Application Insights
