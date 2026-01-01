## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_update_channel' filter.
 *
 * @param mixed $ret 
 * @param mixed $uid 
 * @param mixed $name 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_update_channel_callback( $ret, $uid, $name, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_update_channel', 'my_microsub_update_channel_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$uid`
- `$name`
- `$user_id`

## Files

- [includes/class-rest-controller.php:323](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L323)
```php
\apply_filters( 'microsub_update_channel', null, $uid, $name, $user_id )
```



[← All Hooks](Hooks)
