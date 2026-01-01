## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_mute' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param string $url 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_mute_callback( $ret, $channel, string $url, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_mute', 'my_microsub_mute_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$channel`
- *`string`* `$url`
- `$user_id`

## Files

- [includes/class-rest-controller.php:617](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L617)
```php
\apply_filters( 'microsub_mute', null, $channel, $url, $user_id )
```



[← All Hooks](Hooks)
