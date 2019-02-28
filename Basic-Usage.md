A plugin directed towards the more programmatic Wordpress developer. The main goal for CPT Registrator is to eliminate the repeated code found when defining many custom post types; this will also result in much less code in general.

__Heavily In Progress__

# Examples

## Defining a Simple CPT

1. Supply name of post type. Will be used to generate the dashboard labels.
2. Next, generate all required arguments for registering a CPT. You can optionally supply a dashicon class. Default: 
dashicons-admin-post
3. Optional method call. Here you can override Wordpress's default slug definition
4. Finally, register the post type with WordPress. Internally, this will call `register_post_type`

```php
CPT::create( 'Book' ) 
    ->set_args('dashicons-book-alt')
    ->set_rewrite( 'book' )
    ->register();
```

## Defining a CPT with some more overrides
`set_args` has an optional second argument that will allow you to override certain key-value pairs in the argument 
 associative array

```php
CPT::create( 'Recipe' )
    ->set_args( 'dashicons-admin-appearance', array(
        'supports'  => array( 'title', 'excerpt' ),
     ))
    ->set_rewrite( 'recipe' )
    ->register();
```

# Where To Place Your Definitions In Your Codebase
__TODO__