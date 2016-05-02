A [[Static Component]] is useful whenever the the same structure of information is to be displayed multiple times on the same [[Page]] with different pieces of information.  One example is when several different instances are being displayed on the same [[Page]], with each instance rendering the same template.

# Usage

## Installation

Like a regular [[Component]], a [[Static Component]] is created as an extension of the cricket core class.  The major difference is that instead of the render() method, the [[Static Component]] has a renderStatic() method which takes a single argument (the data being passed into the component at run-time).

```php
use cricket\core\StaticComponent

class MyStaticComponent extends StaticComponent {

  public function renderStatic($inData) {
    /* Process $inData */
    $this->renderTemplate('templates/_StaticComponent.php',array(
      /* Results from processing $inData */
    ));
  }
}
```

Just as with any other [[Component]], the static component is installed on a [[Container]] using the addComponent method.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    protected function init() {
        $this->addComponent(new MyStaticComponent('my_static_component'));
    }

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyPage.php',array(
        ));
    }
}
```

## Synchronous Rendering

In the parent [[Container]]'s template, the [[Static Component]]'s ID is referenced, along with the data to be passed into it.  Additionally needed is a render_id, which is a unique div ID to which the component should render to.  In this case, the [[Component]]'s ID (my_static_component) may be reused since it is possible to have several copies of the [[Static Component]] on the [[Page]].

```HTML

$cricket->static_component('my_static_component',$this_render_id,$data)

```

## Asynchronous Rendering

```
$this->renderDynamicStaticComponent($inContainerElementID,$inComponentID,$inRenderID,$inRenderData);
```