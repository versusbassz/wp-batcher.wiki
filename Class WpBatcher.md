## How to use
```php
use \Versusbassz\WpBatcher\WpBatcher;

$iterator = WpBatcher::get_posts( $args = [
	'post_type' => 'product',
	'post_status' => 'publish',
] )
	->set_items_per_page( 250 );

foreach ( $iterator as $product ) {
	// do smth with $product (changing custom fields, synchronization with external APIs, etc.)
}
```

## Wrapper methods
The methods of `WpBatcher` class encapsulate WP-core functions with the same names:  
[get_posts()](https://developer.wordpress.org/reference/functions/get_posts/),
[get_users()](https://developer.wordpress.org/reference/functions/get_users/),
[get_terms()](https://developer.wordpress.org/reference/functions/get_terms/),
[get_comments()](https://developer.wordpress.org/reference/functions/get_comments/).  
The methods return `CallbackIterator` and you can use its methods to change some settings.

Parameters like `posts_per_page`, `paged` (related to a certain entity) are rewritten by the library,
don't provide them to these methods.
See `Forbidden args` comments below for details.  
Other parameters are not changed and are passed to WP-core functions as is.

```php
use \Versusbassz\WpBatcher\WpBatcher;

/**
 * Forbidden args: paged, posts_per_page, nopaging
 * Foreach key/value: int / WP_Post 
 */
WpBatcher::get_posts( $args = [] ): CallbackIterator;

/**
 * Forbidden args: paged, number
 * Foreach key/value: int / WP_User
 */
WpBatcher::get_users( $args = [] ): CallbackIterator;

/**
 * Forbidden args: offset, number 
 * Foreach key/value: int / WP_Term
 */
WpBatcher::get_terms( $args = [] ): CallbackIterator;

/**
 * Forbidden args: paged, number
 * Foreach key/value: int / WP_Comment
 */
WpBatcher::get_comments( $args = [] ): CallbackIterator;
```

## WpBatcher::callback()
If the current wrapper methods are not enough, you can use this method.  
It's just a simple wrapper to initialize raw [CallbackIterator](https://github.com/versusbassz/wp-batcher/wiki/Class-CallbackIterator)
with all default [Features](https://github.com/versusbassz/wp-batcher/wiki/Features) and to write less code. 

The example of usage:
```php
use \Versusbassz\WpBatcher\WpBatcher;

// Provide a callback that will fetch data you want to iterate over.
// Pls, pay attention to the signature (parameters) of the callback.

$iterator = WP_Batcher::callback( function ( $paged, $items_per_page ) {
    $query = new \WP_Query( [
        'post_type' => [ 'post' ],
        'post_status' => [ 'publish' ],
        'paged' => $paged,
        'posts_per_page' => $items_per_page,
        'orderby' => 'ID',
        'order' => 'ASC',
    ] );

    return $query->posts;
} );

foreach ( $iterator as $cur_post ) {
	// payload
}
```

## Source code
https://github.com/versusbassz/wp-batcher/blob/main/src/WpBatcher.php
