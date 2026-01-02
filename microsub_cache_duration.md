
Filters the cache duration for Microsub feeds.

## Auto-generated Example

```php
/**
 * Filters the cache duration for Microsub feeds.
 *
 * @param int $duration 
 * @param mixed $string 
 * @return int The filtered value.
 */
function my_microsub_cache_duration_callback( int $duration, string ) {
    // Your code here.
    return $duration;
}
add_filter( 'microsub_cache_duration', 'my_microsub_cache_duration_callback', 10, 2 );
```

## Parameters

- *`int`* `$duration` Cache duration in seconds.
- `string` $type     Feed type: 'news', 'events', or 'feed'. Other variable names: `$type`

## Files

- [includes/adapters/class-wordpress.php:379](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L379)
```php
\apply_filters( 'microsub_cache_duration', $duration, $type )
```



[← All Hooks](Hooks)
