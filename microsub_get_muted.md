## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_get_muted' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_get_muted_callback( $ret, $channel, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_get_muted', 'my_microsub_get_muted_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$channel`
- `$user_id`

## Files

- [includes/class-rest-controller.php:634](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L634)
```php
\apply_filters( 'microsub_get_muted', null, $channel, $user_id )
```



[← All Hooks](Hooks)
