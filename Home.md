## Do I need it?
Probably, you don't need this library and you should just use `while/for` + `wp_suspend_cache_addition()`. That's fine.

But if you have many such actions in your codebase and `wp_suspend_cache_addition()` isn't enough, probably, the library is a good option.

## Pages
- [Class WpBatcher](https://github.com/versusbassz/wp-batcher/wiki/Class-WpBatcher) - start from this page, this is the main interface of the library
- [Class CallbackIterator](https://github.com/versusbassz/wp-batcher/wiki/Class-CallbackIterator) - the iterator itself
- [Features](https://github.com/versusbassz/wp-batcher/wiki/Features) - what the iterator does under the hood

## Misc
You can even use the code from [Cleaners](https://github.com/versusbassz/wp-batcher/blob/main/src/Cleaners.php) class directly
(everything else is just wrappers).
