# Installation

create project via composer:
```
composer create-project alisahanyalcin/infinity-core:dev-master app-name
cd app-name
```
or run the following command directly:
````
git clone https://github.com/alisahanyalcin/InfinityCore.git
cd InfinityCore
composer install
`````

# Configuration

if you want to change base url or environment or change app path etc. you can edit `application/config/AppConfig.php`
<br>
if you want to use the database connection you have to edit to dbConfig in `application/config/DBConfig.php`

# Quick Usage

````php
<?php
require __DIR__ . '/vendor/autoload.php';

use InfinityCore\Core\Application; // import the application class
use InfinityCore\Application\config\AppConfig;

$app = new Application(); // Create new application

$app->router->get('/', 'HomeController@index');

//e.g. test 404 - Not Found
$app->router->error(function () use ($app) {
    $app->load::view('errors/'.AppConfig::pageNotFoundErrorView, [
        'statusCode' => '404',
        'messageTitle' => 'Page Not Found',
        'message' => 'Sorry, but the page you were trying to view does not exist.'
    ]);
});

$app->run(); // run the application
````

and now you have to create HomeController in `application/controllers/HomeController`

````php
<?php

namespace InfinityCore\Application\controllers;

use InfinityCore\Core\BaseController;

class HomeController extends BaseController
{
    public function __construct()
    {
        parent::__construct();
    }

    public function index()
    {
        $this->load->view('layout/header');
        $this->load->view('home', ['name' => 'InfinityCore']);
        $this->load::view('layout/footer');
    }
}
````

and now you have to create home view and layouts in `application/views`

`application/views/home.php`
```php
<h1>
    Welcome to{% if name %} {{name}} {% endif %}
</h1>
<p>
    {{name}} is a PHP framework for building web applications.
</p>
```

and now create layouts folder and create files header.php and footer.php

`application/views/layouts/header.php`
```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Infinity Core</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        * {
            line-height: 1.2;
            margin: 0;
        }
        html {
            width: 100%;
            height: 100%;
            color: #888888;
            display: table;
            text-align: center;
            font-family: sans-serif;
        }
        body {
            display: table-cell;
            vertical-align: middle;
            margin: 2em auto;
        }
        h1, h2 {
            color: #555;
            font-size: 2em;
            font-weight: 400;
        }
        p {
            margin: 0 auto;
        }
    </style>
</head>
<body>
```

`application/views/layouts/footer.php`
```html
</body>
</html>
```
