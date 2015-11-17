Modals were originally created by creating a [[ModalComponent]] or a [[DialogComponent]].  Now any component can be rendered as a modal by using [[ModalComponent]] as a wrapper.

[[_TOC_]]

#Standard Modals

## Template Rendering

The most common implementation of render is done through templates.  The renderTemplate method requires a template name and optionally an associative array of arguments.  The keys of the array will become the variable names in the template file.  Please refer to the [[Templating]] section to learn about where template files are stored. A component using renderTemplate is shown below.

```php
<?php

use cricket\core\Component;

class MyModalComponent extends Component {

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyModalComponent.php',array(
        ));
    }
}
```


```php
<?php

use cricket\core\Component;
use cricket\contrib\modal\BSModalLauncher;

class MyModalLauncherComponent extends Component {

    public function action_launch_modal(){
        $comp = new MyModalComponent('MyModalComponent';  
        $this->addComponentAsModal("My Modal",500,$comp);
    }
    public function renderTemplate() {
        $this->renderTemplates('templates/_MyModalLauncherComponent.php',array(
        ));
    }
}
```