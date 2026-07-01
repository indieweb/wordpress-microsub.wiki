
Filters the timeout for events API requests.

## Auto-generated Example

```php
/**
 * Filters the timeout for events API requests.
 *
 * @param int $timeout 
 * @return int The filtered value.
 */
function my_microsub_events_api_timeout_callback( int $timeout ) {
    // Your code here.
    return $timeout;
}
add_filter( 'microsub_events_api_timeout', 'my_microsub_events_api_timeout_callback' );
```

## Parameters

- *`int`* `$timeout` Timeout in seconds.

## Files

- [includes/adapters/class-wordpress.php:589](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L589)
```php
\apply_filters( 'microsub_events_api_timeout', 8 )
```



[← All Hooks](Hooks)
