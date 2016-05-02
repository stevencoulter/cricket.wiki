# Installation

## Standard (Synchronous) Installation

Installing a [[Component]] to a [[Container]]s will load the [[Component]] in a synchronous fashion.  At page load, all [[Component]]s will be instantiated and the initial response will contain the rendered content of all installed [[Component]]s.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    protected function init() {
        $this->addComponent(new MyLeftComponent('left_component'));
        $this->addComponent(new MyRightComponent('right_component'));
    }

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyPage.php',array(
        ));
    }
}
```

## Dynamic Installation