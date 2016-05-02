# Installation

## Standard (Synchronous) Installation

A [[Component]] may be installed on any [[Container]]s ([[Page]]s or other [[Component]]s).  The first argument passed to [[Component]] is it's ID, which will be used to identify the component in the template file of the [[Container]] to which it is installed.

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

MyPage's template file can then place the components by referencing their IDs.

```php
<?php

$tpl->extend('templates/_BasePage.php');

$tpl->block_start('content');

?>

    <div class='row'>
        <div class='col-md-6'>
            <?= $cricket->component('left_component'); ?>
        </div>
        <div class='col-md-6'>
            <?= $cricket->component('right_component'); ?>
        </div>
    </div>

<?php

$tpl->block_stop('content');
```

## Dynamic Installation