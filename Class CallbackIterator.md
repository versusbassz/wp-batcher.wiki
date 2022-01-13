## How to use

```php
use \Versusbassz\WpBatcher\CallbackIterator;

$iterator = (new CallbackIterator())
	// Provide a callback that will fetch data you want to iterate over.
	// Pls, pay attention to the signature (parameters) of the callback
	->set_fetcher( function ( $paged, $items_per_page ) {
		$query = new \WP_Query( [
			'post_type' => [ 'post' ],
			'post_status' => [ 'publish' ],
			'paged' => $paged,
			'posts_per_page' => $items_per_page,
			'orderby' => 'ID',
			'order' => 'ASC',
		] );

		return $query->posts;
	} )

	// During iteration instead of fetching N (e.g.: 1000) items for one time
	// the object will fetch X (e.g.: 100) values Y (e.g.: 10) times.
	// This setting is about X value.
	// Default value: 100
	->set_items_per_page( 50 )

	// If you need to restrict the total quantity of processed items (for some reason).
	// Default value: 0 (No limit)
	->set_limit( 1000 )

	// Suspends WP cache addition (it's done before a cycle)
	// and unsuspends it when the cycle has got finished.
	// Switchs off ->use_cache_clearing() logic.
	// Disabled by default.
	->use_cache_suspending()
	
	// Clears object cache before fetching each chunk of items (except 1st chunk)
	// Enabled by default.
	->use_cache_clearing();

	foreach ( $iterator as $post ) {
		$value = wp_remote_retrieve_body( wp_remote_get( "https://example.org/api/{$post->ID}/" ) );
		$update_result = update_post_meta( $post->ID, 'test_field', $value );
	}
```

## Source code
- https://github.com/versusbassz/wp-batcher/blob/main/src/CallbackIterator.php - the wrapper over `BaseIterator`
- https://github.com/versusbassz/wp-batcher/blob/main/src/BaseIterator.php - all the logic is here

## Debugging
To dump the internal state of an iterator object:
```
$state = $iterator->dump();
// $state is an assoc array ("prop name" => "prop value")
```

## Adding, removing features
[About Features](https://github.com/versusbassz/wp-batcher/wiki/Features)

```php
use \Versusbassz\WpBatcher\CallbackIterator;
use \Versusbassz\WpBatcher\Feature\CacheCleaner;
use \Versusbassz\WpBatcher\Feature\WpActionsRestorer;

$iterator = (new CallbackIterator())
    ->set_fetcher( /* callback here */ )
    ->add_feature( (new CacheCleaner ) )
    ->add_feature( (new WpActionsRestorer ) );

// removing (only before $iterator starts)
$iterator->remove_feature( WpActionsRestorer::class );
```
