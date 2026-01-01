## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_create_channel' filter.
 *
 * @param mixed $ret 
 * @param mixed $name 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_create_channel_callback( $ret, $name, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_create_channel', 'my_microsub_create_channel_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$name`
- `$user_id`

## Files

- [includes/class-rest-controller.php:306](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L306)
```php
\apply_filters( 'microsub_create_channel', null, $name, $user_id )
```



[← All Hooks](Hooks)
