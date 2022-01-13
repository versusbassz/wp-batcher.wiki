## What are Features in general
Features are instances of `\Versusbassz\WpBatcher\Feature\Feature` class and they have to implement at least one of interfaces:
- `\Versusbassz\WpBatcher\Event\OnStart` - is triggered immediately before the iterator starts working
- `\Versusbassz\WpBatcher\Event\AfterEachChunk` - is triggered after each chunk of items has been handled
- `\Versusbassz\WpBatcher\Event\OnFinish` - is triggered after each chunk of items has been handled

Feature do tasks (memory clearing mostly) during the lifecycle of an iterator.  
Logic of these tasks is extracted to `\Versusbassz\WpBatcher\Cleaners` class.  
So you can use logic from [Cleaners](https://github.com/versusbassz/wp-batcher/blob/main/src/Cleaners.php) class 
directly if you don't need all OOP wrappers from the library.

## The default Features
[Source code](https://github.com/versusbassz/wp-batcher/tree/main/src/Feature)

### CacheCleaner
Task: clears the object cache after each chunk of items has been processed  
Events: `AfterEachChunk`

### CacheSuspender
Task: suspends object cache addition before the iterator starts and unsuspends it when the iterator finishes  
Events: `OnStart`, `OnFinish`

### WpActionsRestorer
Task: backups state of `$wp_actions` global variable before the iterator starts and restores this state after each chunk of items has been processed  
Events: `OnStart`, `AfterEachChunk`, `OnFinish`

### WpdbQueriesLogCleaner
Task: Clears `$wpdb->queries` property after each chunk of items has been processed  
Events: `AfterEachChunk`

### WpQueryGcProblemsFixer
Task: Removes unnecessary links to WP_Query objects from some filters  
Events: `AfterEachChunk`

## Creating custom Feature
See how the [default Features](https://github.com/versusbassz/wp-batcher/tree/main/src/Feature) are created.

And the simple example of logging after processing each chunk of items:
```php
use \WP_CLI;
use Versusbassz\WpBatcher\Feature\Feature;
use Versusbassz\WpBatcher\Events\AfterEachChunk;

class SimpleLoggerExample extends Feature implements AfterEachChunk {
	protected $chunks_counter = 0;

	public function afterEachChunk() {
		++$this->chunks_counter;
		WP_CLI::log("Chunk #{$this->chunks_counter} has been handled.")
	}
}
```

You also need to provide an instance of such new Feature to `CallbackIterator` instance. The example:
```php
WP_Batcher::get_posts()
    ->add_feature( new SimpleLoggerExample() );
```
