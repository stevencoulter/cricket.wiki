Modals were originally created by creating a [[ModalComponent]] or a [[DialogComponent]].  Now any component can be rendered as a modal by using [[ModalComponent]] as a wrapper.

[[_TOC_]]

# Instantiating Modals

## Standard Modals

First, create the [[Component]] that you wish to render as a modal.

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
Next, set up a [[Component]] to launch this modal from an [[Action]].

```php
<?php

use cricket\core\Component;

class MyModalLauncherComponent extends Component {

    public function action_launch_modal(){
        $comp = new MyModalComponent('MyModalComponent');  
        $this->addComponentAsModal("My Modal",500,$comp);
    }
    public function renderTemplate() {
        $this->renderTemplates('templates/_MyModalLauncherComponent.php',array(
        ));
    }
}
```

## BootStrap Modals

To use the bootstrap version of the modal, install the trait BSModalLauncher from Contrib.

```php
<?php

use cricket\core\Component;
use cricket\contrib\modal\BSModalLauncher;

class MyModalLauncherComponent extends Component {
    use BSModalLauncher;

    public function action_launch_modal(){
        $comp = new MyModalComponent('MyModalComponent');  
        $this->addComponentAsModal("My Modal",500,$comp);
    }
    public function renderTemplate() {
        $this->renderTemplates('templates/_MyModalLauncherComponent.php',array(
        ));
    }
}
```

# Known Issues

addComponentAsModal cannot currently be called from a [[Page]], they must be called from a [[Component]].