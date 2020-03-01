## How to add a (static) page to a Laravel application

It's wise to read the Laravel documentation if you get stuck.

### Add a route

When an URL is called Laravel will attempt to match it against a route. The route translates the URL to a Controller method which will be called whenever that route is visited.

So open up ```[root]/routes/web.php``` and add the following entry (or whatever you want):

```
Route::get("static-page", "StaticPageController@getStaticPage")->name("static-page");
```

### Create the controller method

So if your controller does not exists yet go ahead and create it, and place something like the following code in it:

```
<?php

namespace App\Http\Controllers;

class StaticPageController extends Controller
{
    public function getStaticPage()
    {
        return view("pages/static-page");
    }
}
```

### Create the view

Create the view file in your ```[root]/resources/views``` directory. In my case it'd would be ```[root]/resources/views/pages/static-page.blade.php```.

And place whatever content you want in there. You can extend a template and include partials and a lot of other nice stuff thanks to the blade templating system. But you don't have to use it. For examples see the views in the PoC (specifically look at those in the ```[root]/packages/Tessify/Core/resources``` directory.

Laravel comes with the Blade templating system out of the box, and if you wan't to make use of that you'll have to prepend the extension with ```.blade``` like shown in the example above.

### Linking to routes

Remember the ```->name('');``` you declared in the route? You can use that to link to your endpoints within the views.
For example: ```<a href="{{ route('static-page') }}">Static page!</a>```.

### Package routes

Laravel packages are basically the same as a regular laravel application. They (should) have a similar directory structure and files. So whether you created your route/ctrl/views in the laravel app itself or in a package, it's all  the same in the end.

### Checklist

- [ ] Create route (endpoint)
- [ ] Create controller
- [ ] Create view
- [ ] Create link somewhere