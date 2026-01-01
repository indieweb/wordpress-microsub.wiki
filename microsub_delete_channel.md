## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_delete_channel' filter.
 *
 * @param mixed $ret 
 * @param mixed $uid 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_delete_channel_callback( $ret, $uid, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_delete_channel', 'my_microsub_delete_channel_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$uid`
- `$user_id`

## Files

- [includes/class-rest-controller.php:339](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L339)
```php
\apply_filters( 'microsub_delete_channel', null, $uid, $user_id )
```



[← All Hooks](Hooks)
