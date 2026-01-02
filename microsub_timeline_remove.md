## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_timeline_remove' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param mixed $entries 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_timeline_remove_callback( $ret, $channel, $entries, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_timeline_remove', 'my_microsub_timeline_remove_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$channel`
- `$entries`
- `$user_id`

## Files

- [includes/class-rest-controller.php:489](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L489)
```php
\apply_filters( 'microsub_timeline_remove', null, $channel, $entries, $user_id )
```



[← All Hooks](Hooks)
