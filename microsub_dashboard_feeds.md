
Filter to register dashboard RSS feeds with Microsub.

Plugins can use this to expose their dashboard RSS widgets.

## Auto-generated Example

```php
/**
 * Filter to register dashboard RSS feeds with Microsub.
 * 
 * Plugins can use this to expose their dashboard RSS widgets.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_microsub_dashboard_feeds_callback( array array ) {
    // Your code here.
    return array;
}
add_filter( 'microsub_dashboard_feeds', 'my_microsub_dashboard_feeds_callback' );
```

## Parameters

- *`array`* `array` $feeds Array of feeds, each with 'id', 'name', and 'url' keys. Other variable names: `$array`

## Files

- [includes/adapters/class-wordpress.php:449](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L449)
```php
\apply_filters( 'microsub_dashboard_feeds', array() )
```



[← All Hooks](Hooks)
