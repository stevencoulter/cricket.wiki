## Classes
There are four primary classes that make up a Cricket application:

**Application**<br/>
Provides global configuration

**Module**<br/>
A collection of pages and components that define a specific functional unit that might be shared between multiple applications.   A module does not need to be bundled with the application and can live anywhere accessible on the PHP include_path.   In the absence of an explicitly defined module, the there is a default module that delegates to the main Application.

**Page**<br/>
A page class represents a web page that can be addressed uniquely with a specific url.   Url to page class mapping has a flexible default automatic convention, but the Module class can modify that mapping in any way it chooses.  Does not necessarily need to be bundled within the module or application as long as it lives anywhere on the PHP include_path.

**Component**<br/>
A component is an object that is a child of a page, or another component. A component (or page) indicates where its child components should render within its own template, but is otherwise insulated from the rendering and behavior its its children.


