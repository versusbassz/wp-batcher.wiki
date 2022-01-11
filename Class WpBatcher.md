## Example of usage
```php
use \Versusbassz\WpBatcher\WpBatcher;

$iterator = WpBatcher::get_posts( $args = [
    'post_type' => 'product',
] );

foreach ( $iterator as $product ) {
    // do smth with $product (changing custom fields, synchronization with external APIs, etc...)
}
```

## Methods
Just wrappers over native WP functions.  
They return CallbackIterator with logic related to a certain entity.
Parameters like `posts_per_page`, `paged` (relative to a certain entity) will be rewritten by the library.
Other parameters won't be changed and are.

```php
use \Versusbassz\WpBatcher\WpBatcher;

WpBatcher::get_posts( $args = [] ): CallbackIterator;
// forbidden args: posts_per_page, paged
// foreach key/value: int / WP_Post

WpBatcher::get_users( $args = [] ): CallbackIterator;
// forbidden args: posts_per_page, paged // TODO
// foreach key/value: int / WP_Post // TODO

WpBatcher::get_terms( $args = [] ): CallbackIterator;
// forbidden args: posts_per_page, paged // TODO
// foreach key/value: int / WP_Post // TODO

WpBatcher::get_comments( $args = [] ): CallbackIterator;
// forbidden args: posts_per_page, paged // TODO
// foreach key/value: int / WP_Post // TODO
```


## Method ::callback()
Just a wrapper to write less code to initialize raw CallbackIterator
```php 
// TODO 
```
