## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_get_blocked' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_get_blocked_callback( $ret, $channel, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_get_blocked', 'my_microsub_get_blocked_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$channel`
- `$user_id`

## Files

- [includes/class-rest-controller.php:701](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L701)
```php
\apply_filters( 'microsub_get_blocked', null, $channel, $user_id )
```



[← All Hooks](Hooks)
