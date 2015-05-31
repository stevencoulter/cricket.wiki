Actions are how user interaction maps to a particular method on the [[Component]] or [[Page]] that is rendering the template.  Actions are hierarchical, meaning that cricket first checks the component that is rendering the template call, followed by that component's parents, grandparents, etc.  If none of the component hierarchy contains the action method, the page is then checked for the action method.  Actions can also be used to pass data to the component, and come built-in with the ability to display an indicator.

[[_TOC_]]

# Basic actions

In a cricket template, use the CricketContext's call method with a parameter of the action's name.  These are most commonly placed on user-driven events, such as onclick or onchange.

```html
<button onclick="<?= $cricket->call('save') ?>">Save</button>
```

Actions can also be used as hypertext references by using call_href.

```html
<a href="<?= $cricket->call_href('save') ?>">Save</a>
```

In your [[Component]] class, create an action method, with your action's name prefixed by 'action_'.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {
    
    public function action_save() {
        /* Do Something */
    }
    ....
}
```

Clicking on the 'Save' button will now execute the code in MyComponent's action_save() method.

## Asynchronous actions

call and call_href are synchronous calls, meaning that one action must be completed before the next one can be started.  By removing session dependence, actions can be called asynchronously using call_async.  You must ensure that your action method does not rely on any state data.

```html
<button onclick="<?= $cricket->call_async('save') ?>">Save</button>
```

# Indicators

Cricket contains a built in call for creating an indicator, the indicator() method.  Passing the indicator's name as the third argument to call will automatically start the indicator when the action is initiated and stop the indicator when the action is finished.

```html
<button onclick="<?= $cricket->call('save', array('id'=>1, 'type'=>0),'my_indicator') ?>">
    Save
    <?= $cricket->indicator('my_indicator'); ?>
</button>
```

# Data Passing

## Passing PHP Data

Actions can also be used to pass data to the component.  This is accomplished by passing a second argument to call, an array of the data.

```html
<button onclick="<?= $cricket->call('save', array('id'=>1, 'type'=>0)) ?>">Save</button>
```

These data are then sent through POST and can be recovered in the action method by using getParameter.

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {
    
    public function action_save() {
        $id = $this->getParameter('id');
        $type = $this->getParameter('type');
        /* Do Something */
    }
    ....
}
```

Alternatively, the getParams() method will return an associative array of all data passed to the action method.

## Passing JavaScript Data

Behind the scenes, call translates PHP to JavaScript.  Passing JavaScript data is nice when you want to pull the value of some user modifiable input and pass it along to the component.  The cricket_ajax JavaScript looks as follows 

```javascript
cricket_ajax(action_url,data,indicator);
```

In order to pass JavaScript data, you must write the the call yourself.  The action's url is discovered through the CricketContext object.  In our example above, this would translate to

```html
<button onclick="cricket_ajax('<?= $cricket->component->getActionUrl('save') ?>',{'id':1,'type':0})">Save</button>
```