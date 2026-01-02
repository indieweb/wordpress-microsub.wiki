## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_get_channels' filter.
 *
 * @param array $array 
 * @param mixed $user_id 
 * @return array The filtered value.
 */
function my_microsub_get_channels_callback( array $array, $user_id ) {
    // Your code here.
    return $array;
}
add_filter( 'microsub_get_channels', 'my_microsub_get_channels_callback', 10, 2 );
```

## Parameters

- *`array`* `$array`
- `$user_id`

## Files

- [includes/class-rest-controller.php:276](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L276)
```php
\apply_filters( 'microsub_get_channels', array(), $user_id )
```



[← All Hooks](Hooks)
