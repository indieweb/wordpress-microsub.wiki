
Filters the location used for WordPress Events.

## Auto-generated Example

```php
/**
 * Filters the location used for WordPress Events.
 *
 * @param array $location 
 * @param int   $user_id 
 * @return array The filtered value.
 */
function my_microsub_events_location_callback( array $location, int $user_id ) {
    // Your code here.
    return $location;
}
add_filter( 'microsub_events_location', 'my_microsub_events_location_callback', 10, 2 );
```

## Parameters

- *`array`* `$location` Location array.
- *`int`* `$user_id` Current user ID.

## Files

- [includes/adapters/class-wordpress.php:544](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L544)
```php
\apply_filters( 'microsub_events_location', $location, $user_id )
```



[← All Hooks](Hooks)
