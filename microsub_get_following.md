## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_get_following' filter.
 *
 * @param array $array 
 * @param mixed $channel 
 * @param mixed $user_id 
 * @return array The filtered value.
 */
function my_microsub_get_following_callback( array $array, $channel, $user_id ) {
    // Your code here.
    return $array;
}
add_filter( 'microsub_get_following', 'my_microsub_get_following_callback', 10, 3 );
```

## Parameters

- *`array`* `$array`
- `$channel`
- `$user_id`

## Files

- [includes/class-rest-controller.php:524](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L524)
```php
\apply_filters( 'microsub_get_following', array(), $channel, $user_id )
```



[← All Hooks](Hooks)
