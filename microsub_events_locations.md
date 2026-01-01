
Filter the list of locations to try for events.

## Auto-generated Example

```php
/**
 * Filter the list of locations to try for events.
 *
 * @param Microsub\array[] $locations 
 * @param int              $user_id 
 * @return Microsub\array[] The filtered value.
 */
function my_microsub_events_locations_callback( Microsub\array[] $locations, int $user_id ) {
    // Your code here.
    return $locations;
}
add_filter( 'microsub_events_locations', 'my_microsub_events_locations_callback', 10, 2 );
```

## Parameters

- *`Microsub\array[]`* `$locations` Location arrays.
- *`int`* `$user_id` Current user ID.

## Files

- [includes/adapters/class-wordpress.php:305](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L305)
```php
\apply_filters( 'microsub_events_locations', $locations, $user_id )
```



[← All Hooks](Hooks)
