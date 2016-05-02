Components are the fundamental building blocks of cricket.  They define a self-contained section of content that can be updated independently of any other Components on a [[Page]].  Components only have a single method that the user is required to implement, render.  Any amount of data can be rendered.

[[_TOC_]]

# Installing Components

A component can be installed on a [[Page]] or on other [[Components]]s.  The first argument passed to [[Component]] is it's ID, which will be used to identify the component in the template file of the [[Container]] which it is installed.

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

#Rendering

## Template Rendering

The most common implementation of render is done through templates.  The renderTemplate method requires a template name and optionally an associative array of arguments.  The keys of the array will become the variable names in the template file.  Please refer to the [[Templating]] section to learn about where template files are stored. A component using renderTemplate is shown below.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {

    public function render() {
        $this->renderTemplate('templates/_MyComponent.php',array(
            'title' => 'Some Title',
            'description' => 'Some Description'
        ));
    }
}
```

A template for this component would then look something like

```html
<h2><?= $title ?></h2>
<p><?= $description ?></p>
```

## Closure Rendering

Using anonymous functions, or closures, is useful when there is very little for a component to display and a separate file to house the template is overkill.  The renderFunction method is used for this.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {

    public function render() {
        $title = 'Some Title';
        $description = 'Some Description';

        $this->renderFunction(function($cricket, $template) use ($title, $description) {
            echo "<h2>{$title}</h2><p>{$description}</p>";
        });
    }
}
```

## String Rendering

Templates can also be rendered and saved to a string.  This is a useful feature when making a print-out or sending an email with an HTML body containing the same layout as your page.

```php
<?php

    public function sendEmail() {
        $emailBody = $this->renderTemplateToString('templates/_MyComponent.php',array(
            'title' => 'Some Title',
            'description' => 'Some Description'
        ));
    
        ...
    }

```

## JSON Rendering

When creating an API, a JSON output is often useful.  This is done by calling renderJSON, which echos the json_encoded version of the array passed to it.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {

    public function render() {
        $this->renderJSON(array(
            'title' => 'Some Title',
            'description' => 'Some Description'
        ));
    }
}
```

#Updating

A component's invalidate() method causes it to be re-rendered through AJAX during the next update.  This is useful when user interaction, perhaps through [[actions]], causes the component's content to change.  The following example shows a simple counter, where each click on the update button will modify the component's state as well as what the user sees on their screen.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {
    $this->count = 0;

    public function action_increase_count() {
        $this->count+=1;
        $this->invalidate();
    }

    public function render() {
         $this->renderTemplate('templates/_MyComponent.php',array(
            'count' => $this->count,
        ));
    }
}
```

The following template is used.

```html
    Count is: <?= $count ?><br>
    <button onclick="<?= $cricket->call('increase_count') ?>">Increase Count</button>
```

#Communication

Following the object-oriented paradigm, components are capable of sending messages to and receiving messages from other components  (see the [[messaging]] system for a more detailed description).  Messaging is useful when an action performed on one component modifies data displayed by another component.  For a simple example, we can split the counter into two components, one that updates and maintains the count, and another that displays it.

```php
<?php

use cricket\core\Component;

class MyCountUpdater extends Component {
    const MESSAGE_COUNT_UPDATED = 'MyCountUpdater.message_count_updated';

    $this->count = 0;

    public function action_increase_count() {
        $this->count+=1;
        $this->broadcastMessage(MyCountUpdater::MESSAGE_COUNT_UPDATED, $this->count);
    }

    public function render() {
        $this->renderFunction(function($cricket, $template) {
            echo '<button onclick="'.$cricket->call('increase_count').'">Increase Count</button>';
        });
    }
}
```

```php
<?php

use cricket\core\Component;
use cricket\core\Container;

class MyCountDisplay extends Component {

    public function receiveMessage($inMessage, $inData, Container $inSender) {
        switch($inMessage) {
            case MyCountUpdater::MESSAGE_COUNT_UPDATED:
                $this->_count = $inData;
                $this->invalidate();
        }
    }

    public function render() {
        $count = $this->_count;
        $this->renderFunction(function($cricket, $template) use ($count){
            echo "Count is: {$count}<br>";
        });
    }
}
```