TODO:  Add illustrations where needed

The information below is not meant to be exhaustive documentation on each of these topics.  Please consult the other pages in this WIKI for more details

### Classes
There are four primary classes that make up a Cricket application:

**[[Application]]**<br/>
Provides global configuration

**[[Module]]**<br/>
A collection of pages and components that define a specific functional unit that might be shared between multiple applications.   A module does not need to be bundled with the application and can live anywhere accessible on the PHP include_path.   In the absence of an explicitly defined module, the there is a default module that delegates to the main Application.

**[[Page]]**<br/>
A page class represents a web page that can be addressed uniquely with a specific url. You will define Page subclasses to handle each type of page in your application. Url to page class mapping has a flexible default automatic convention, but the Module class can modify that mapping in any way it chooses.  Does not necessarily need to be bundled within the module or application as long as it lives anywhere on the PHP include_path.

**[[Component]]**<br/>
A component is an object that is a child of a page, or another component.  You will define Component subclasses to handle each type of independent content or functional area.  A component (or page) indicates where its child components should render within its own template, but is otherwise insulated from the rendering and behavior its its children.

### Content Rendering and MVC
Cricket follows a typical lightweight MVC pattern.  Pages and Component classes (the Controllers), prepare the data to be rendered (the Model), and hand it off to its template (The View).   There is typically a one-to-one mapping between the a Page/Component and its template, but a Page/Component could have zero or more templates and can dynamically choose between them at render time.

There is no formalized model class within cricket.   The model data is simply a PHP array that gets based into the template from the Page/Component when its time to render.

### [[Action Methods]]
Most cricket applications load a page and then allows to user to perform operations on that page which may update one or more of its components.    These operations are called "actions".  An action is a special method in your Page or Component subclass that can be called directly from a user interaction.  For example, the user might click a button which would invoke an action method on its component.  That component could update its data, then invalidate itself (force it self to be re-rendered), and / or broadcast and event that the page, or other components might be interested in.

### State Management
By default, when a URL is loaded, a new Page instance is created and stored with a new instance-id.  When cricket generates a URL that references an action method on that page (or one of its child components), the instance-id of that class is embedded in the URL.  On subsequent requests where the URL contains the instance-id, the pre-existing Page and child components will be reloaded, operated on and re-saved.   This allows all of your state data to be stored in your Page and Component subclass instance variables.  This is a key concept in Cricket.

In most Cricket applications, the URLs that contain the instance-id are only used for AJAX based actions and those URLs are never visible to the user.   The user only sees the top level URL without the instance-id.

Old page instance data is aged out as defined by your application settings.

Pages and Components are not stored in the PHP $_SESSION.  Cricket has its own pluggable backing store system that defaults to the file system.  Alternate implementations that use MySQL, MongoDB, and Memcache are forthcoming.

Pages also have other storage options, such as STATELESS (never save the page), and PRESERVED, which, after it creates the first instance (for your session), only that instance is used until you close your browser.

While Cricket does not use the PHP $_SESSION for storage, it does start the start the session (except for STATELESS pages), using cookie settings that you can define in your application.   We are planning the remove this session dependency in the future, although your app is free to continue to start the session if needed.

### Templates
Rather than introduce something new to learn, Cricket uses PHP itself for the its template language (although we may introduce pluggable template systems in Future versions.)

Templates are standard PHP files that receive the data to render from its owning Page or Component instance.  In addition to receiving the data to render, templates also receive a $cricket proxy object that provides utilities and access methods for common template tasks.  For example, its important that templates never construct their own internal Urls.  You would ask the $cricket object to create urls to other pages, static resources (images, js, css), and to create urls to invoke action methods (ajax) on the page and component instances.

Although a template file is never served directly to a user in the same way that an image, or css file might be, it is considered a static resource within Cricket.   

### Static Resources
All static resources are located by Cricket using a well defined search path that encourages encapsulation of the component or page.

Page or Component class in in cricket may have a folder with the same name as the class.  For example, if you have a page class named PageUsers that lives in a class file called PageUsers.php, you could have a folder called PageUsers which would be it's Resource Folder.   Its very important to know that the resource folder is located using the name of the File that contains the class, not the class name itself.  This allows private components that live within a page's class file to share the page classes Resource Folder.

A page or component can request a file system path, or Url to a specific static resource (or template).  Cricket searches for that resource starting with the Resource Folder of the current class.   If it does not find the resource, it repeats the process for all parent class in the inheritance hierarchy.  If it still doesn't find the resource and the object is a component, it then repeats the search process using the Page inheritance hierarchy.   

Creative use of the resource search path allows you do share resources at the page level using a common base page class.   This also allows resource overriding by subclassing a component and then placing a different version of the resource within the subclasses resource folder. 

### Entry Point and URL Dispatching
Unlike most PHP applications, cricket applications have a single fixed entry point (per module).  This entry point defines the "context root" of your application and dispatches to the appropriate class using the "path info" portion of the Url.

> Here is an example.  Please note that its common in Cricket to use something like mod_rewrite to hide the PHP extension from the user.   For clarity I will show the .php here.

> http://www.mysite.com/page.php/home<br/>
> Using default conventions, this Url maps to the PageHome class in the app\pages namespace
>
> http://www.mysite.com/page.php/some/other/path/to/contacts<br/>
> This Url maps to the fully qualified class name of app\pages\some\other\page\to\PageContacts

The reason for the app\pages namespace prefix and the class naming convention (contacts -> PageContacts) is largely for security.  We don't want to make it possible to someone to just invoke any class on the include_path by naming it in the Url.   This default mapping behavior can be modified at the Application or Module level if desired.

### Auto Loading
Cricket has its own auto loader but should play well with others.  It simply does a literal translation from namespace to file system path and does an include_once on that file.   It ensures that if the file doesn't exist in the include_path or doesn't contain the desired class, that no side effects occur and the next loader in the chain gets a chance to try.

The PSR-0 and PSR-4 standards were recently evaluated for Cricket and the jury is still out.   

