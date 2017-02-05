Welcome to the first tutorial on building a restaurant app. This first tutorial is mostly foundational and will lay a solid ground work to be built upon later. Part of these tutorials are step by step while other parts require you to fill in the blanks. This was written for Visual Studio, however, there is nothing that can't be done in Xamarin Studio or Visual Studio Mac. Please ask the group as you have questions so everyone can learn!

# 1. Project Setup
Create a new project in Visual Studio or Xamarin Studio. Make a `Blank Xaml App (Xamarin Forms Portable)`. 

# 2. Delete Platforms Not Targeted (Visual Studio 2015 only)
This step can be skipped on VS 2017 RC and Xamarin studio since the templates doesn't contain the old project types.
 
The unused projects are for Windows and WinPhone. Windows Covers Windows Desktop 8 and WinPhone is for Windows Phone 8.1. Remember to delete these on the file system. Deleting these projects will reduce the amount of time NuGet needs to install packages.

The UWP package supports the phone and desktop for Windows 10. I like to have the UWP project around so I can test things on my desktop.

# 3. Install Nuget Packages
The following NuGets need to be installed for projects in the solution. Visual Studio makes this very easy. Right Click on the Solution in the Solution Explorer and select `Manage NuGet packages for solution…`. In Xamarin Studio, the packages have to be added to all the projects individually.
* Xamarin.Forms (Update to latest pre-release version)
* FreshMVVM
* Xam.Plugins.Messaging
* Xam.plugin.Geolocator
* Plugin.Share
* Propertychanged.Fody
* Acr.UserDialogs
* Newtonsoft.Json

# 4. Pages and PageModels
In the PCL project, Add a folder for `Pages` and `PageModels`. FreshMVVM Resolves the names of the pages by convention so this name is important. Pages should all be postfixed with `Page` and PageModels should be postfixed with `PageModel`. Add a class for each of the following page models and make them inherit from `FreshBasePageModel` and use the Fody attribute `[ImplementPropertyChanged]`:
* ContactPageModel
* GalleryPageModel
* MapPageModel
* MenuPageModel
* SpecialOffersPageModel

Add a `Forms Xaml Page` for each of the page models

# 5. Create a Tabbed Page
The entry point in every Xamarin Forms app is the `App.xaml.cs` file. The `MainPage` of this app is set in the constructor. This is the first page that will be shown. This page needs replaced with a `FreshTabbedNavigationContainer`. The navigation container then needs to have tabs added for each of the page models created earlier. Finally, the `MainPage` needs to be set as the `TabbedContainer`.

#6. The Menu
Every good restaurant app needs to say what is available to eat. The menu will be a listview with cells that show a thumbnail, an item name and a description. For now, static data will be used. At the next meetup we will tie this to Azure so it can be dynamically updated.

In the Models, add a Model for a `MenuItem`. Base the model on the json used below. (http://jsonutils.com/ is handy for taking json and outputting C# code.)

In the Xaml for the menu page, add a `ListView` with an `ImageCell`. Bind the `ItemsSource` on the `ListView` to `MenuItems`. Next, on the cell, bind the `Text` property to `Name`, the `Detail` property to `Description` and the `Image` property to `ThumbnailUri`.

In the `MenuPageModel`, create a `List<MenuItem> MenuItems`. Then, `override` the `Init` method and load the following Json:

```
[
    {
        "Name": "All American Cheeseburger ",
        "Description": "American cheese, lettuce, tomato, pickles, mayo & mustard",
        "Price": ".99",
        "ThumbnailUri": "http://bit.ly/2kg8DYx"
    },
    {
        "Name": "Utah Cheeseburger",
        "Description": "American cheese, lettuce, tomato, pickles, & fry-sauce",
        "Price": ".99",
        "ThumbnailUri": "http://bit.ly/2kg8DYx"
    },
    {
        "Name": "Mushroom Bacon Swiss",
        "Description": "Mushrooms, mushroom sauce, bacon, swiss, lettus, tomato & mayo",
        "Price": ".39",
        "ThumbnailUri": "http://bit.ly/2kg8DYx"
    },
    {
        "Name": "Bacon Ranch Burger",
        "Description": "Bacon, American cheese, lettuce, tomato, onion & ranch dressing",
        "Price": ".99",
        "ThumbnailUri": "http://bit.ly/2kg8DYx"
    },
    {
        "Name": "Cheesesteake Burger",
        "Description": "Steak, pepperjack, swiss, peppers, onion, mushrooms, with horseradish & mayo",
        "Price": ".69",
        "ThumbnailUri": "http://bit.ly/2kg8DYx"
    }
]
```

# 7. Finish Setup
## Android
Now that we have an app in place, we need to name the app. In the Android Project settings, set the Application Name, Package Name, Version Number, and Version Name.

Note: See this for package naming info http://stackoverflow.com/a/6273935
## iOS
In the iOS project properties in iOS Application, set the application name, identifier, Version and Build.

## UWP
The UWP settings are in the Project.appxmanifest file. Under Application, set the DisplayName. Under Packaging, set the Package display name

# Finished First Tutorial
In this tutorial, you created an app and laid a foundation that will scale comfortably. This can be run on Android, iOS, or Windows 10. For additional information, check out the GitHub Page for FreshMVVM.

## Extra Credit
Replace the Image Cell with a custom cell:
* Show the Price
* Replace the Image with a `FFImageLoading.CachedImage`