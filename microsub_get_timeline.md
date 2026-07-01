## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_get_timeline' filter.
 *
 * @param array $string_list 
 * @param mixed $channel 
 * @param mixed $args 
 * @param mixed $user_id 
 * @return array The filtered value.
 */
function my_microsub_get_timeline_callback( array $string_list, $channel, $args, $user_id ) {
    // Your code here.
    return $string_list;
}
add_filter( 'microsub_get_timeline', 'my_microsub_get_timeline_callback', 10, 4 );
```

## Parameters

- *`array`* `$string_list`
- `$channel`
- `$args`
- `$user_id`

## Files

- [includes/class-rest-controller.php:441](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L441)
```php
\apply_filters( 'microsub_get_timeline', array( 'items' => array() ), $channel, $args, $user_id )
```



[← All Hooks](Hooks)
