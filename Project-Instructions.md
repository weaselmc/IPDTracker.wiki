# Xamarin Hamburger Menu – Master Detail Pages
In Xamarin the fly out menu is constructed with a Master Detail Page project. This allows for a master root page that contains the menu in either in line or fly out (pop up) modes. So to begin create a new Xamarin cross-platform project and select the Master Detail project type.
 
This will create a project with a tabbed page and a number of view pages. We then want to add a new Master Detail Page called RootPage.xaml. To do this select the views folder and right click selecting Add > New Item. Then in the new item page select Xamarin.Forms and Master Detail Page
 
This will create 3 new pages (RootPage.xaml, RootPageMaster.xaml and RootPageDetail.xaml) and a model class (RootPageMenuItem.cs).  We want to reorganise the structure of these pages to better fit with our project. 
To begin move the RootPageMenuItem.cs model class in to the Models folder and change it’s namespace to be in the Models namespace. You will notice that the constructor contains a TargetType setter that sets a default page to open when a new item is added to the menu collection, if one is not specified when it is instantiated. We don’t want or need that so comment it out.
 
Next we need to alter the start page in the App.xaml.cs constructor. It currently will load the MainPage from the project however it needs to be set to the new RootPage.
 
We then want to alter the RootPageDetail.xaml file so we can use it as our billing entries page. Begin by renaming the file to BillingPage.xaml and the class to BillingPage in both the xaml and xaml.cs files.
 
 
We will also need to create a BillingPageViewModel class in the ViewModel section and a BillingEntry data class in the Models section of our project.  
Modeles\BillingEntry.cs
 
 
 
You will notice that we have added the INotifyPropertyChanged interface so that when an item’s property is changed the UI is made aware of this and updates. As it stands the Items collection will not function this way. For the BillingPageViewModel make a copy of the ItemsViewModel and change it use the new BillingEntry data class.
 
 
 
We can now create a ViewModel from the RootPageMaster page. Start by adding the new RootPageMasterViewModel class to the ViewModels section of your shared project.
 
Then cut the view model class from the RootPageMaster.xaml.cs and paste it into the new ViewModel class we just created.
 
Once we have pasted in the view model code we need to modify it so that it has menu items for the Items Page, Billing Page and About Page. Ensure that you enter the appropriate typeof Page for each item.
This enables the navigation between the 3 pages using the hamburger menu. Next we want to allow for adding and editing of items and billing entries. There is already an ItemDetailPage and NewItemPage. We can use those and add in similar pages for billing entries. To allow us to use the ItemDetailPage for editing we will alter the pages labels into Entry boxes and add in two way binding so that we can modify the information back to the data store. We will also add the Update, Delete and Cancel buttons to the toolbar.
 
We also need the event handlers in the ItemDetailPage.xaml.cs.
 
These event handlers will use the MessagingCenter to send the update and delete requests back to the ViewModel. The Cancel event handler will simply pop the current edit page off the navigation stack returning to the previous page. Because the item is being edited directly we can’t use the actual item in the observable collection. Instead we will make a copy of it and edit that item. On updating we then transfer the data across to the list and allow the INotifyPropertyChanged eventhandler push an update to the UI.
 
Then in the ItemViewModel we need to add the registration for the MessagingCenter Update and Delete events.
 
 
We can now duplicate, or copy, this for billing entries in a BillingEntryDetailPage and NewBillingEntryPage. So, create a copy of the ItemDetailPage and NewItemPage and rename it for Billing Entry. Refactor it so that the classes are also changed to reflect the new name.
They will also need corresponding view models. Which can also be copied from the Item view models.
BillingEntryDetailPage.xaml
 
BillingEntryDetailPage.xaml.cs
 
 
 
 
When copying the page, you should only need to change the BillingEntry names. However, in the BillingEntryPageViewModel we need to make sure that the New, Update and Delete items are changed to reflect the event triggering from the BillingEntryDetailsPage and NewBillingEntryPage.
 
 
 
As the EntryDataStore doesn’t exist yet this will not function properly. As we are going to switch the data source across to SQLite this will be resolved. Looking through the existing data store we can modify this to use SQLite instead of the MockDataStore. This will mean creating an ItemsDataStore and BillingEntriesDataStore. To begin this process, we need to add in the sqlite-net-pcl Nuget package. When adding packages ensure that you select all the projects.
 
This will give us access to create a simple SQLite database file and use async methods to access the data. This will work best with a single class that creates and contols the connection and data store classes to access the tables that are created in the database. So make this create a new static class in the services folder called DataStore.cs. This class will need to be customised so that it can create the database file regardless of the platform.

We also need to change the interface IDataStore so that the data returned is int instead of a bool.
 
We can then create the data stores for the tables. Create a new class in the services folder called DBEntryStore.cs, it will inherit from IDataStore. In the constructor we will make the table if it doesn’t exist. Then create methods to match the datastore interface methods.
 
 
 
We then need to do the same for the items. Create a new class called DBItemStore.cs, also inherit from IDataStore. 
 
 
 
We also need to modify the data classes so that SQLite can identify the primary key. Add the using SQLite; statement and [PrimaryKey] above the GUID public class.
 
Next, we modify the BaseViewModel so that it uses the new DataStores instead of the MockDataStore that was being used previously for items.
 
As the projects get more complicated with multiple tables with different data stores it would make more sense to place this in a separate class that will only use the appropriate data store. In which case we could use a datastore class instance with the same name and replicate the code more easily in our other view models.
Another issue that needs to be addressed is with the TimePicker control. It currently doesn’t support a 24-hour mode in Xamarin. This is being addressed in v3 and can be tested in beta. Right now the only solution compatible with v2.5 is to create a custom renderer for the control that changes it for each platform.

Time for icons. To create the icons, we will use the Iconize FontAwesome classes. To make sure that the correct package is installed we need to add a new Iconize repository. Using the settings in the nuget package manager you can add in Iconizer at https://ci.appveyor.com/nuget/iconize .
 Using NuGet add both the packages to all the projects. If the version is not 3+ make sure that you have set the source packages correctly so that it is using the Iconize repo or all.
 
We then need to modify our project to use the Iconize Navigation pages and Toolbar items to be able to add in the icons.
Creating Azure App Service
We now want to shift our data source to a cloud service. We will use Microsoft Azure to do this. You need to have a trial account to do this that you link to a Microsoft account. Once connected to the portal you will need to create a new Mobile App Service. From the portal select a new resource>Mobile>Mobile App
 
Then we need to enter the name and resource group for our service. The service name will need to be unique in azure as it will be used as for the http end point of the service. This will allow us to keep any new resources we make together and more easily managed. This will be important if we start to scale up our application and require more robust data solutions. A Service plan will be created automatically and can be configured or altered at a later stage. It is important to consider the location of our service and data store so that they are close to each other and close to our target market.
 


You also have the option to enable Application Insights which provides extensive debugging information to your applications and through the web interface. The plan will require a data connection. The service has a built in easy tables option that allows for a SQLite instance attached to the service. This is fine for testing and creation purposes but shouldn’t be used in production cases. Once this is created we should have a new service that we can check is working. To do so we can go to the website of the service.
 
I have created a data connection to an SQL Database for use with my service. We will use the Entity Framework to interface with that data base through the connection.
For this we will create a new project in Visual Studio. Select .Net Core and ASP .Net Core Web Application. Give it an appropriate name.
 
Next select the API Template and click OK.
 
This will create the framework for us to create our modified web service.  We can use the tutorial from https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-2.0 as a reference. 
We will start by adding in our data model class. Create a Module Folder to place the class into. And create a new class called BillingEntry.cs.
BillingEntry.cs## 
namespace IPDTrackerWebApp.Model
{
    public class BillingEntry
    {
        public Guid Id { get; set; }
        public string ClientName { get; set; }
        public DateTime BillingDate { get; set; }
        public TimeSpan BillingTime { get; set; }
        public string Notes { get; set; }
        public DateTime LastModified { get; set; }
    }
}

Next we will add our data context and use the Entity Framework to interface with our data collection. We will need Microsoft.EntityFrameworkCore.SqlServer and Microsoft.EntityFrameworkCore.Tools. Once we have those we can create the data context class. Create a new class either in a DataContext folder or put it in the root of the project. Call the class IPDContext.cs. 
You will need references to your Models and Microsoft.EntityFrameworkCore

IPDContext.cs## 
using IPDTrackerWebApp.Model;
using Microsoft.EntityFrameworkCore;

namespace IPDTrackerWebApp
{
    public class IPDContext : DbContext
    {
        public DbSet<BillingEntry> BillingEntries { get; set; }

        public IPDContext(DbContextOptions<IPDContext> options) : base(options)
        {

        }        
    }
}
After we have our context we need to inject it into our service in the Statup class (startup.cs) ConfigurationServices method. Startup will also need references to our Models and the EntityFrameworkCore.
The example uses reference to the inMemoryDataBase which is fine for testing. However we are using an sql server and as such we will change the reference to use UseSqlServer.
public void ConfigureServices(IServiceCollection services)
        {
            //can use different connection types for a local data store
            services.AddDbContext<IPDContext>(opt =>
                opt.UseSqlServer("IPDTrackerConnection")); //use Azure connection string
            services.AddMvc();        
        }
Next we want to add in a controller class that is how the API will function. It will expose methods to allow us access to the data. To do this right click on the controllers folder and select Add>Controllers… This will start the new controller wizard.
 
Select API Controller with actions, using Entity Framework and click Add.
 
Select the Model and Context that we created earlier and click Add.
 
In older projects you had to add a new item from Web>ASP .Net> API Controller Class. 
 
You will need to modify the controller class adding in the specific code for each of the major API instances (GET, POST, PUT and DELETE). It will need a reference to your Model and the EntityFrameworkCore. You could add this controller using the new scaffold Item with Entity Framework support.
IPDTrackerController.cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using IPDTrackerWebApp.Model;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

// For more information on enabling Web API for empty projects, visit https://go.microsoft.com/fwlink/?LinkID=397860

namespace IPDTrackerWebApp.Controllers
{
    [Route("api/BillingEntries")]
    public class IPDTrackerController : Controller
    {
        private readonly IPDContext _context;

        public IPDTrackerController(IPDContext context)
        {
            _context = context;
        }

        // GET: api/<controller>
        [HttpGet]
        public IEnumerable<BillingEntry> Get()
        {
            return _context.BillingEntries;
        }

        // GET api/<controller>/5
        [HttpGet("{id}")]
        public async Task<IActionResult> Get(string id)
        {
            Guid _Id = new Guid(id);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }
            var billingEntry = await _context.BillingEntries.SingleOrDefaultAsync(e => e.Id == _Id);

            if (billingEntry == null)
            {
                return NotFound();
            }

            return Ok(billingEntry);
        }

        // POST api/<controller>
        [HttpPost]
        public async Task<IActionResult> Post([FromBody]BillingEntry entry)
        {
            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            _context.BillingEntries.Add(entry);
            await _context.SaveChangesAsync();

            return CreatedAtAction("Get", new { id = entry.Id }, entry);
        }

        // PUT api/<controller>/5
        [HttpPut("{id}")]
        public async Task<IActionResult> Put([FromBody]BillingEntry entry)
        {
            //Guid _Id = new Guid(id);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            //if (_Id != entry.Id)
            //{
            //    return BadRequest();
            //}

            _context.Entry(entry).State = EntityState.Modified;

            try
            {
                await _context.SaveChangesAsync();
            }
            catch (DbUpdateConcurrencyException)
            {
                if (!BillingEntryExists(entry.Id))
                {
                    return NotFound();
                }
                else
                {
                    throw;
                }
            }

            return NoContent();
        }

        // DELETE api/<controller>/5
        [HttpDelete("{id}")]
        public async Task<IActionResult> Delete(string id)
        {
            Guid _Id = new Guid(id);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var billingEntry = await _context.BillingEntries.SingleOrDefaultAsync(e => e.Id == _Id);
            if (billingEntry == null)
            {
                return NotFound();
            }

            _context.BillingEntries.Remove(billingEntry);
            await _context.SaveChangesAsync();

            return Ok(billingEntry);
        }

        private bool BillingEntryExists(Guid id)
        {
            return _context.BillingEntries.Any(e => e.Id == id);
        }
    }
}

We also want to make sure that we have created our database properly in SQL. To do this we want to use the NuGet Console and run Add-Migration InitialCreate. Information for this is founs at https://docs.microsoft.com/en-au/ef/core/get-started/aspnetcore/new-db?view=aspnetcore-2.0
 
This will create a Migrations folder and migration classes that we can use.
 
 
To use it we add a databse migration call in our Startup class ConfigureServices method:
public void ConfigureServices(IServiceCollection services)
        {
            //can use different connection types for a local data store
            services.AddDbContext<IPDContext>(opt =>
                opt.UseSqlServer("IPDTrackerConnection")); //use Azure connection string
            services.AddMvc();
            services.BuildServiceProvider().GetService<IPDContext>().Database.Migrate();
        }
If we make changes to our data source, we can modify the Migration and our class and database should update when we publish the application. Ensure that you run Update-Database from the Nuget console to push the changes.
Finally we need to publish the Web App to our mobile service in Azure. Right click on the project and select Publish.
 
Select to publish to an Existing Azure Application and click Publish
 
Make sure that you are connected to your Microsoft account that has access to the Mobile App we created earlier. Select the appropriate subscription and then select the Mobile App to publish to.
 
Once you have found and selected the correct Mobile App click Ok. This will create a publishing profile. You can then publish the API App to Azure by clicking on Start under publish or enable continuous updating which will automatically publish changes as you make them. We will just do a simple publish.
 
 
Once completed this will open a webpage to the newly published site and test that it responds and functions. As we haven’t put any pages in the wwwroot it will generate a 404 error. We can check the dashboard to ensure that the service is running, if it isn’t we need to do some debugging. To do this we may need to use a local instance of an SQL database and modify our startup class to accommodate this.
Ensure that you are connecting to /api/BillingEnteries as the source. This should return an empty Json collection. You can also download and use Postman to create json requests to see if the data connection is working properly. However, we will connect up our client and test the data storage. Before we do that we want to remove the Items from the base project that is no longer required.
Comment out the menu option for the Items page from the the RootPageMasterViewModel.
 
Alter the RootPage.xaml to load the BillingPage instead of the ItemsPage.
 
You can then remove any pages or classes that refer to the items class to clean out the project. (eg items.cs, itemspage.xaml etc)
From a MasterDetailPage sample Xamarin project with an Azure backend copy the AzureDataStore class. This will enable us to connect to our azure data service. As the old IDataStore interface uses boolean returns so the azure file needs to be modified to return integers. We will return the web status code or an error code.
AzureDataStore.cs
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;
using Plugin.Connectivity;
using IPDTracker.Models;

[assembly: Xamarin.Forms.Dependency(typeof(IPDTracker.Services.AzureDataStore))]
namespace IPDTracker.Services
{
	public class AzureDataStore : IDataStore<BillingEntry>
	{
		HttpClient client;
		IEnumerable<BillingEntry> items;

		public AzureDataStore()
		{
			client = new HttpClient();
			client.BaseAddress = new Uri($"{App.AzureBackendUrl}/");

			items = new List<BillingEntry>();
		}

		public async Task<IEnumerable<BillingEntry>> GetItemsAsync(bool forceRefresh = false)
		{
			if (forceRefresh && CrossConnectivity.Current.IsConnected)
			{
				var json = await client.GetStringAsync($"api/billingentries");
				items = await Task.Run(() => JsonConvert.DeserializeObject<IEnumerable<BillingEntry>>(json));
			}

			return items;
		}

		public async Task<BillingEntry> GetItemAsync(string id)
		{
			if (id != null && CrossConnectivity.Current.IsConnected)
			{
				var json = await client.GetStringAsync($"api/billingentries/{id}");
				return await Task.Run(() => JsonConvert.DeserializeObject<BillingEntry>(json));
			}

			return null;
		}

		public async Task<int> AddItemAsync(BillingEntry item)
		{
			if (item == null || !CrossConnectivity.Current.IsConnected)
				return 404;
            item.DateModified = DateTime.Now;
			var serializedItem = JsonConvert.SerializeObject(item);

			var response = await client.PostAsync($"api/billingentries", new StringContent(serializedItem, Encoding.UTF8, "application/json"));

			return (int)response.StatusCode;
		}

		public async Task<int> UpdateItemAsync(BillingEntry item)
		{
			if (item == null || item.Id == null || !CrossConnectivity.Current.IsConnected)
				return 404;
            item.DateModified = DateTime.Now;
            var serializedItem = JsonConvert.SerializeObject(item);
			var buffer = Encoding.UTF8.GetBytes(serializedItem);
			var byteContent = new ByteArrayContent(buffer);

			var response = await client.PutAsync(new Uri($"api/billingentries/{item.Id}"), byteContent);

			return (int)response.StatusCode;
		}

		public async Task<int> DeleteItemAsync(string id)
		{
			if (string.IsNullOrEmpty(id) && !CrossConnectivity.Current.IsConnected)
				return 404;

			var response = await client.DeleteAsync($"api/billingentries/{id}");

            return (int)response.StatusCode;

        }
	}
}
In the App.xaml.cs of the IPDTracker project add an AzureBackendUrl.
 
The references for the iOS and Android projects also need to be altered with System.Net.Http being added to both
 
Ideally we would want to use the connectivity class to test that we have a connection to our data source. If it can’t then we swap to local storage. We will do this by modifying the view model when it accesses the cloud storage with a try and catch below is an example of the modification in the delete command structure.
Items.Remove(_entry);
                    try
                    {
                        await AzureDataStore.DeleteItemAsync(_entry.Id.ToString());
                    }
                    catch
                    {
                        await LocalDataStore.DeleteItemAsync(_entry.Id.ToString());
                    },
Use GitHub to compare the last 2 commits and find the altered changes in the view model that are required.
It would also be useful to create the cache properly and write changes to the cache and upload those changes to the cloud data source. The Azure Client and SQLite Azure client link normally takes care of that. At this point, due to project incompatibilities, it isn’t possible. Instead we can add a simple sync module that will upload any stored items that we have cached. 
SyncService.cs
using IPDTracker.Models;
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Xamarin.Forms;

namespace IPDTracker.Services
{
    public static class SyncService
    {
        public static IDataStore<BillingEntry> LocalDataStore =>
            DependencyService.Get<IDataStore<BillingEntry>>() ?? new LocalDataStore();
        public static AzureDataStore AzureDataStore = DependencyService.Get<AzureDataStore>();

        public static async Task SyncAsync()
        {
            var items = await LocalDataStore.GetItemsAsync(true);
            if(items.Count<BillingEntry>() != 0)
            {
                foreach(var item in items)
                {
                    item.DateModified = DateTime.Now;
                    try
                    {
                        await AzureDataStore.AddItemAsync(item);
                        await LocalDataStore.DeleteItemAsync(item.Id.ToString());
                    }
                    catch
                    {
                        Debug.WriteLine(item.Id.ToString() + " failed to sync.");
                    }
                }
            }

            await Task.CompletedTask;
        }
    }
}

# Improvements
This system doesn’t work with changed items or deleted items. We would need to implement a proper system that can track all CRUD operation changes. Swagger could also be used to add a response page that identifies the API we made and describes it functions.
