## Available since version 0.1.0 ##
php-htmlfilter removes not allowed elements. Only &lt;script&gt; is not allowed by default.
The usage of this filter may be done by either passing the pertaining configuration into the [__construct()] (#Using Constructor) or by using [Parser::configureElements($elements)] (#Using configureElements) method

##Using Constructor##
```php
<?php
//prepare our configuration
$config = array(
    'configureElements' => array(
        array('name'=>'script', 'permission' => 0),
        array('name'=>'aside', 'permission' => 1),
    )
);

//create a new instance of the filter, 
//while passing configs into the construct
$htmlFilter = new \HtmlFilter\Filter($config);
```

## Using configureElements ##
```php
<?php

$filter = new HtmlFilter\Filter();

$elementConfiguration = array(
    array('name'=>'script', 'permission' => 0),
    array('name'=>'aside', 'permission' => 1),
);

$filter->configureElements($elementConfiguration);
```