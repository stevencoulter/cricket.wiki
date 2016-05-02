Dynamic component rendering allows an initial HTTP response to populate a portion of the [[Page]] content, while allowing other portions to load asynchronously afterwards.  This is useful whenever a certain portion of a page takes much longer to load than other parts, for instance a [[Component]] that does an API call or a lengthy database query.   

# Functionality


# Installation

## Standard (Synchronous) Installation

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

## Dynamic Installation