## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_timeline_mark_read' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param mixed $entries 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_timeline_mark_read_callback( $ret, $channel, $entries, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_timeline_mark_read', 'my_microsub_timeline_mark_read_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$channel`
- `$entries`
- `$user_id`

## Files

- [includes/class-rest-controller.php:449](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L449)
```php
\apply_filters( 'microsub_timeline_mark_read', null, $channel, $entries, $user_id )
```



[← All Hooks](Hooks)
