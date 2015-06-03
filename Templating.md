[[Page]]s and [[Component]]s are capable of rendering templates.  Templates can follow a separate inheritance path than the PHP classes.

[[_TOC_]]

# Basic Concepts

## Rendering

[[Page]]s and [[Component]]s are abstract classes which are required to implement a render() method.  The most common case of this is template rendering.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    public function render() {
        $this->renderTemplate('templates/_MyPage.php',array(
            'title' => 'Some Title',
            'body' => 'Some Content'
        ));
    }
}
```

renderTemplate takes an associative array of parameters, and the keys of this array become variables that the template can use.  Templates are commonly stored in the [[Page]]'s local resources folder, a folder with the same name as the [[Page]] class.

    MyPage/
        templates/
            _MyPage.php
    MyPage.php

The template file, usually prefixed with an _, then can make use of the variables passed to it.

```html
<html>
    <head>
        <title>
            <?= $title ?>
        </title>
    </head>
    <body>
        <p>
            <?= $body ?>
        </p>
    </body>
</html>
```

If your template variable is iterative, it is common practice to use PHP's alternative syntax in the template files

```html
<? foreach ($things as $thing): ?>
    <h2><?= $thing ?></h2>
<? endforeach; ?>
```

## Blocks

Templates can be divided into sections called blocks.  These may or may not contain default content.  If a block is not implemented, the default content will be used.

```html

    <body>
        <? $tpl->block_start('top') ?>
            <div>
                Default Header
            </div>
        <? $tpl->block_end('top') ?>
        
        <? $tpl->block('footer') ?>
    </body>

```

## Extensions  

Templates make use of block by extending other templates.  Suppose our example above is the resource _Body.php.  We can extend and implement the footer block.

```html
<? $tpl->extend_template('templates/_Body.php'); ?>

    <? $tpl->block_start('footer') ?>
        <p>This is my footer</p>
    <? $tpl->block_end('footer') ?>
```

# Resources

## Local Resources

Without appending a preceding / to a the first argument provided to renderTemplate(), cricket will first look in the [[Page]]'s resources folder, a folder with the same name and case as the [[Page]]'s class name, but without the PHP extension.  By convention, the pages resource folder usually has a substructure consisting of templates, img, js, and css folders.   


    MyPage/
        templates/
            _MyPage.php
        img/
            sample.img
        js/
            sample.js
        css/
            sample.css
    MyPage.php

These resources are available to the template by using the resource_url() method

```html
<img src="<?= $cricket->resource_url('img/sample.img') ?>" />
```

## Hierarchical Resources

Now, suppose that MyPage extends a common BasePage.  If the _MyPage.php template is not found in MyPage's resource folder, the resources folder of it's parent class, BasePage is then checked.

```php
<?php

class MyPage extends BasePage {
    ...
}
```
If the file is found in BasePage's resource folder, it is then rendered.

    BasePage/
        templates/
            _MyPage.php
    MyPage/
        templates/
            <empty>
    BasePage.php
    MyPage.php

If the template file exists in both the MyPage's and BasePage's resources folder, the version in MyPage's folder is used.

    BasePage/
        templates/
            _MyPage.php
    MyPage/
        templates/
            _MyPage.php
    BasePage.php
    MyPage.php

These same rules apply to [[Component]]s.

## Static Resources

Resources can also be made available to all [[Page]]s and [[Component]]s by placing them in a common folder and referencing them with a preceding /.

    app/
        pages/
            MyPage/
                templates/
                    _MyPage.php
            MyPage.php
    resources/
        templates/
        img/
            global.jpg

These are used in the template by specifying the path, proceeded with a /

```html
<img src="<?= $cricket->resource_url('/resources/img/global.img') ?>" />
```