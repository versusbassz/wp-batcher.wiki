This page contains just random notes of the maintainer.  
There is a big chance that this info is useless for you and you don't need to read that.

## TODO in docs
- [ ] Ignoring parameters of a callback (hacky)
- [ ] it's for usage in CLI SAPI (wp-cli)
- [ ] it does more actions than just `wp_suspend_cache_addition()`
- [ ] building custom WpBatcher::callback() function for different default settings/Features
- [ ] mention sources of ideas/inspiration (ElasticPress, etc.)

## TODO in the project
- docblocks everywhere

## Under the hood
- [x] batching logic
- [x] implement `stop_the_insanity` function
- ~~wp loop functions (if WP_Query is used)~~ --- I think it's not necessary

## Questions
- should it use WP Loop functionality
    - $wp_query->have_posts()
    - $wp_query->the_post()
    - setup_post_data()
- how to get total number to manage fetching paginated data
    - just to check when in some moment next page query returns 0 items ???
        - and maybe provide optional `::set_count_callback()`method (if is set, use it instead of +1 query in main loop)
- do we need fluent interfaces?

## Related docs
- https://www.php.net/manual/en/language.generators.overview.php
    - https://www.php.net/manual/en/class.generator.php
- https://www.php.net/manual/en/language.oop5.iterations.php
- https://www.php.net/manual/en/class.iterator.php
- [php.net - array functions](https://www.php.net/manual/en/function.next.php)
- [php.net - foreach](https://www.php.net/manual/en/control-structures.foreach.php)
- [php.net - callable](https://www.php.net/manual/en/language.types.callable.php)
    - https://habr.com/ru/post/259991/
- [php.net - memory_get_usage()](https://www.php.net/manual/en/function.memory-get-usage.php)

## Misc
- https://actionscheduler.org/
    - https://github.com/woocommerce/action-scheduler
- https://github.com/techcrunch/wp-async-task
    - https://torquemag.io/2016/01/use-asynchronous-php-wordpress/
- `php call object callable property`
    - https://stackoverflow.com/a/34169163
- `header('X-WP-Collections: enabled' );`

## Examples
- ElasticPress
    - [stop_the_insanity() method](https://github.com/10up/ElasticPress/blob/62ca2ee8803bf6ff36aa10949f2662e62f294d03/includes/classes/Command.php#L1220)
    - `git checkout 2.5` to look at the original history of `stop_the_insanity()` method
- ActionSheduler (by WooCommerce)
    - [free_memory() method](https://github.com/woocommerce/action-scheduler/blob/7f4aaf0e01/classes/ActionScheduler_DataController.php#L130)
    - [the plase the free_memory() is called](https://github.com/woocommerce/action-scheduler/blob/7f4aaf0e011bb0b41b266afd479f6935a495231b/classes/WP_CLI/ActionScheduler_WPCLI_QueueRunner.php#L181)
- 10up guide: [link](https://10up.github.io/Engineering-Best-Practices/migrations/)
    - see "Tips to speed up migrations" section especially
- wp.com VIP: [vip_reset_local_object_cache()](https://github.com/Automattic/vip-go-mu-plugins-built/blob/master/vip-helpers/vip-caching.php#L733)
- wp-core phpunit-tests: [\WP_UnitTestCase_Base::flush_cache()](https://github.com/WordPress/wordpress-develop/blob/5.9/tests/phpunit/includes/abstract-testcase.php#L361)
- https://wpscholar.com/blog/creating-better-wordpress-loop/
    - https://github.com/wp-forge/wp-loop
- https://github.com/gdarko/wp-batch-processing (same as my library but targeted to UI, it's not a problem right now)
- https://packagist.org/packages/matthiasweb/wpdb-batch
- https://github.com/Seravo/wp-custom-bulk-actions
- https://github.com/deliciousbrains/wp-background-processing/

## Docker
- [Official WP Docker image](https://hub.docker.com/_/wordpress)
- Lando (3k)
    - [Github](https://github.com/lando/lando)
    - [Docs](https://docs.lando.dev/config/wordpress.html)
    - [Site](https://lando.dev/)
- Wodby (0.6k)
    - [Github](https://github.com/wodby/docker4wordpress)
    - [Docs](https://wodby.com/docs/1.0/stacks/wordpress/local/)
- WP Local Docker (by 10up, 0.3k)
    - [Github](https://github.com/10up/wp-local-docker-v2)

## PHPUnit
- https://phpunit.de/getting-started/phpunit-9.html
- https://github.com/WordPress/wordpress-develop/blob/master/composer.json
- https://github.com/Yoast/PHPUnit-Polyfills/blob/develop/composer.json

## Trash
```php
// add_action( 'init', ...)
// if defined( 'WP_CLI' ) ...
// WP_CLI::add_command( "vs test", ...
    dump( "Hello" );

    dump( memory_get_usage() );

//		$users = get_users([]);
    $users = \Versusbassz\WpBatcher\WpBatcher::get_users([]);

    $real_count = 0;

    foreach ( $users as $user ) {
        ++$real_count;
    }

    dump( count( $users ) );
    dump( $real_count );

    dump( memory_get_usage() );
    dump( memory_get_peak_usage() );

    WP_CLI::success( 'Command finished' );
```
