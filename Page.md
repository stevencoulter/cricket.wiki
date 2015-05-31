Although a Page is capable of receiving messages, processing action requests, and more, I prefer to consider pages primarily as _collections of components_, while occasionally handling permissions and other high-level features that an installed [[Component]] may reference.

[[_TOC_]]

# Simple Pages

## Basic Construction

Like [[Component]], Page is an extension of [[Container]] and requires that the render() method be implemented by the user.  If we believe that the Page represents a collection of components, it is then duty of the page to determine the graphical layout of those components.  Although renderJSON, renderToString, and renderFunction are allowable, Page classes most commonly render templates that are extensions of the [[Application]]'s base template.  See [[Templating]] for more information.  To construct a simple page, we can write the following extension to Page

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyPage.php',array(
        ));
    }
}
```

As all pages in an application will likely follow the same theme, we will construct the following base template, let's call it _BasePage.php

```html
<html>
    <head>
        ...
    </head>
    <body>
        <? $tpl->block('content') ?>
    </body>
</html>
```

Now, MyPage's template can created as as extension of the base template.

```php
<?php

$tpl->extend('templates/_BasePage.php');

$tpl->block_start('content');
/* MyPage's Content */
$tpl->block_stop('content');
```

## Installing Components

The Page's init() method allows for the addition of [[Component]]s.  The first argument passed to [[Component]] is it's ID, which will be used to identify the component in the template file.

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

# Creating a menu

With several Pages extending from a common base template, it is useful to use the base template to construct and populate a menu bar, listing all of the pages in the application.  Currently this functionality does not have any built-in cricket methods, but they are planned for a future release.

First, we let the [[Application]] control what pages are accessible through the menus, by creating a getMenuPages() method.

```php
<?php

    public function getMenuPages() {
        return array(
            array(
                'class' => 'MyPage',
                'label' => 'First Page'
            ),
            array(
                'class' => 'MyOtherPage',
                'label' => 'First Page'
            )
        );
    }
```

To force the population of the menu variables throughout all pages, we will create a BasePage class that will override the renderTemplate method to force in the variables necessary for the menu.  All other pages will need to be adjusted to extend BasePage.

```php
<?php

use cricket\core\Page;
use cricket\core\Application;

class BasePage extends Page {

    public function renderTemplate($inTemplatePath,$inParams = array()) {
        $inParams['menu_pages'] = Application::getInstance()->getMenuPages();
        $inParams['current_page'] = $this->getPageClassName();
        parent::renderTemplate($inTemplatePath,$inParams);
    }
}
```

Now, each page will have menu_pages and current_page entered into their template, and these variables can be used in the base template's menu.

```html
<html>
    <head>
        ...
    </head>
    <body>
        ...
        <ul>
            <? foreach ($menu_pages as $page): ?>
                <? $c = ($page['class'] = $current_page) ? "active" : ""; ?> 
                <li class="<?= $c ?>">
                    <?= $page['label'] ?>
                </li>        
            <? endforeach; ?>
        </ul>

        <? $tpl->block('content') ?>
    </body>
</html>
```