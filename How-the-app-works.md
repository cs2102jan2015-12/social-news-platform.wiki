# How the app works (briefly)

Whenever we send a request to the server:

1. **`./index.php` is hit first**. It loads the `config.php` file and starts up `Application` from `application.php`.  

1. `./application/application.php` then **decides which Controller from `./controllers` to use**.  

1. Controllers in `./controllers` extend the base Controller in `./application/controller.php`. Within each controller, there are **functions that define "routes"** depending on the URL.  

1. `./views/_templates/header.php`, `./views/_templates/footer.php` and the respective routed `.php` file will be **loaded for the user**. This also means that every HTML page you view is divided into three parts: *header*, the main *body* as well as *footer*.  

1. Certain actions will trigger *SQL queries*. The **queries are run** within the "route" functions of each Controller, before the HTML page is rendered.  

## URL mapping to Controllers

Given a URL, we are able to find out which Controller will be **run**, and which **method/route** of the Controller will be called.

For example, given the URL `.../social-news-platform/index.php/auth/login`:

Let us divide the last part of URL into three parts:

- index.php
- auth
- login

In essence,

1. PHP runs index.php, which instantiates `application.php`. `application.php` then **checks the (last two parts of the) URL**. It figures out that the intended _path_ is `auth/`, then `auth/login`.

1. Because the first part of the _path_ is `auth`, `application.php` will **instantiate** `AuthController` from `controllers/auth.php`. (`auth` -> `AuthController`)

1. Because the second part of the _path_ is `login`, `AuthController`, if it has a method called `login()`, it will **run that function**. (`login` -> `login()`)


## Dummy or test controllers

1. Create a dummy controller in `controllers/`. Name it `TestPostController`.

1. Create a function in `TestPostController` called `testing()`.

1. Navigating to `index.php/testpost/testing` should invoke the function/route.

Sample `testing()` code for print debugging:

    public function testing() {

        // Do what you need to do.
        $result = $this->model->doSomething();

        // Print out the result.
        echo var_dump($result);

        // Terminate PHP, so that the output will be shown in the browser.
        exit();
    }