A plugin directed towards the more programmatic WordPress developer. The main goal for CPT Registrator is to eliminate the repeated code found when defining many custom post types; this will also result in much less code in general.

Before moving forward, this documentation will not explain the principles of Object-Oriented PHP. This documentation will also skip the basics of custom WordPress development unless required to explain the purpose of a feature in Registrator.

# Table of Contents
* [Defining A Custom Post Type](#Defining-a-Simple-CPT)
* [Overriding Default Arguments](#Overriding-Preset-Arguments)
* [Example Configuration Files](#Where-To-Place-Your-Definitions-In-Your-Codebase)
* [Helpers](#Helper-Classes-And-Methods)

# Examples

## Defining a Simple CPT

```php
CPT::create( 'Book' ) 
    ->set_args('dashicons-book-alt')
    ->set_rewrite( array(
        'slug'  => 'book',
    ))
    ->register();
```

1. Supply a post type name. Will be used to generate the dashboard labels.
2. Next, generate all required arguments for registering a CPT. You can optionally supply a dashicon class. Default: 
dashicons-admin-post
3. Optional method call. Here you can override Wordpress's default rewrite rules.
4. Finally, register the post type with WordPress. Internally, this will call `register_post_type`

## Overriding Preset Arguments

When setting the arguments for a standard post type, I tried to make reasonable defaults for the most common use cases. However, there are still many cases when the defaults do not fit your use case. `set_args` accepts an optional second argument that will allow you to override certain key-value pairs in the arguments associative array. 

```php
CPT::create( 'Recipe' )
    ->set_args( 'dashicons-admin-appearance', array(
        'supports'  => array( 'title', 'excerpt' ),
     ))
    ->set_rewrite( array(
        'slug'   => 'recipe',
    ))
    ->register();
```

As shown, simply supply the same key-value pairs defined in Wordpress's documentation for the `register_post_type` hook. 

[https://codex.wordpress.org/Function_Reference/register_post_type](https://codex.wordpress.org/Function_Reference/register_post_type)

# Where To Place Your Definitions In Your Codebase

It is highly recommended to move your definitions into a separate file that is then included or required in your `functions.php` files.

## Example 1

At the top of your functions.php file, add the following line. 

```php
require_once ( "inc/custom_post_types.php" ) ;
```

This assumes that you have created a separate include folder in your theme and have created a file called `custom_post_types.php`. Obviously, name this however you will.

Inside this `custom_post_types.php` could be something like:

```php
<?php
use \CPT_Registrator\Base\CPT;

if ( class_exists( '\CPT_Registrator\Base\CPT' ) ) {
    function register_custom_post_types(){
        // Simple Book CPT.
        CPT::create( 'Book' )
            ->set_args('dashicons-book-alt')
            ->set_rewrite( array(
                'slug'  => 'book',
            ))
            ->register();
    }
}

add_action( 'init', 'register_custom_post_types', 10 );
```

All code inside Registrator is namespaced, so in order to use the proper classes, you simply need to add the proper __use__ statements.

To help make sure that you don't call any of these methods before WordPress has executed all plugin loading events, wrap your post type registrations in a function; this function can then be used as the handler in an `add_action` registration. Notice that the priority argument is set to 10. Just to be safe, make sure to set this priority to anything greater than 0.

## Example 2

If you're a little indent OCD, you can instead use the following in your `functions.php`

```php
function require_cpt_config(){
    // Make sure CPT_Registrator is activated.
    if( ! is_plugin_active( 'cpt-registrator/cpt-registrator.php' ) ){
        // Need to activate.
	return false;
    } else {
        // Load CTA Custom Post Types.
        require_once ( 'inc/custom_post_types.php' );
    }
}
add_action( 'admin_init', 'require_cpt_config', 10 );
```

This then allows you to create a `custom_post_types.php` file like:

```php
<?php

use \CPT_Registrator\Base\CPT;

CPT::create( 'Book' )
    ->set_args('dashicons-book-alt')
    ->set_rewrite( array(
        'slug'  => 'book',
    ))
    ->register();
```

__as long as the plugin has been activated__

# Helper Classes And Methods

CPT Registrator comes with a dashicon helper class: mainly for those developing with an IDE that includes autocompletion. Nonetheless, you are free to use the helper class where you see fit. The class currently contains all dashicons documented as of the release of WordPress 5.0. [https://developer.wordpress.org/resource/dashicons/](https://developer.wordpress.org/resource/dashicons/)

```php
use \CPT_Registrator\Helpers\Dashicons;

CPT::create( 'Book' )
    ->set_args(Dashicons::$book)
    ->register();
```

## Make Your CPT and Taxonomies RESTful

Even though you can set the appropriate rest arguments from the `set_args` method, you can also more semantically define your post type's restfullness with `make_restful`.

```php
CPT::create( 'Book' )
    ->set_args(Dashicons::$book)
    ->make_restful() // Optionally include a custom rest_base or rest_controller_class string arguments.
    ->register();
```