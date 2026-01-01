## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_unblock' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param string $url 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_unblock_callback( $ret, $channel, string $url, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_unblock', 'my_microsub_unblock_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$channel`
- *`string`* `$url`
- `$user_id`

## Files

- [includes/class-rest-controller.php:708](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L708)
```php
\apply_filters( 'microsub_unblock', null, $channel, $url, $user_id )
```



[← All Hooks](Hooks)
