Dynamic component rendering allows an initial HTTP response to populate a portion of the [[Page]] content, while allowing other portions to load asynchronously afterwards.  This is useful whenever a certain portion of a page takes much longer to load than other parts, for instance a [[Component]] that does an API call or a lengthy database query.   

A word of warning: different browsers limit the amount of AJAX requests that they can simultaneously process.

# Functionality

Dynamic components have two separate use cases.

Firstly, a dynamic component can be installed on a [[Container]] to offload the rendering of the component to a separate AJAX response.  In this scenario, upon initial [[Page]] load the component first renders an indicator and loading message in it's appropriate template block.  The [[Component]]'s div ID is then placed in the 'update' portion of the [[AjaxResponse]], causing the [[Component]] to invalidate and return a new AJAX response with it's content.

Secondly, a dynamic component can be installed on a [[Container]] _after_ the [[Container]] has been instantiated and rendered.  A script on the [[Container]]'s template can call an [[Action]] which installs and renders the [[Component]].

# Usage

## Standard (Synchronous) Rendering

Installing a [[Component]] to a [[Container]]s will load the [[Component]] in a synchronous fashion.  At page load, all [[Component]]s will be instantiated and the initial response will contain the rendered content of all installed [[Component]]s.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    protected function init() {
        $this->addComponent(new MyComponent('my_component'));

    }

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyPage.php',array(
        ));
    }
}
```

The [[Page]]'s template then contains a placeholder for the [[Component]].

```HTML

<? $cricket->component('my_component') ?>

```

## Dynamic Rendering

### Standard Installation

First, a placeholder div must be available in the parent [[Container]]s template.

```HTML

<div id='my_dynamic_component'></div>

```
The parent [[Page]] or [[Component]] can then install the dynamic component in it's constructor, specifying the div ID that was specified in the template.  Since any [[Component]] may be rendered dynamically, it is still necessary to specify the [[Component]]'s ID as its first argument.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    protected function init() {
        $this->addDynamicAjaxComponent('my_dynamic_component',new MyComponent('my_component'));
    }
}
```
### Dynamic Installation

To install a [[Component]] _after_ it's parent [[Container]] has already been instantiated, the template can be used to specify both a placeholder div and perform an [[Action]] request.


```html

<div id='my_dynamic_component'></div>
<script>
  <?= $cricket->call('install_dynamic_component') ?>
</script>

```

In the parent [[Container]]'s action method, the component can then be installed.

```php
<?php

use cricket\core\Container;

class MyContainer extends Container {

    protected function action_install_dynamic_component() {
        $this->addDynamicAjaxComponent('my_dynamic_component',new MyComponent('my_component'));
    }

}
```