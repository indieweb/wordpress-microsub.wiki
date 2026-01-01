## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_order_channels' filter.
 *
 * @param mixed $ret 
 * @param mixed $channels 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_order_channels_callback( $ret, $channels, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_order_channels', 'my_microsub_order_channels_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$channels`
- `$user_id`

## Files

- [includes/class-rest-controller.php:359](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L359)
```php
\apply_filters( 'microsub_order_channels', null, $channels, $user_id )
```



[← All Hooks](Hooks)
