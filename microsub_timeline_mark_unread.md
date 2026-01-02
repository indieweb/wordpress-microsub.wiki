## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_timeline_mark_unread' filter.
 *
 * @param mixed $ret 
 * @param mixed $channel 
 * @param mixed $entries 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_timeline_mark_unread_callback( $ret, $channel, $entries, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_timeline_mark_unread', 'my_microsub_timeline_mark_unread_callback', 10, 4 );
```

## Parameters

- `$ret`
- `$channel`
- `$entries`
- `$user_id`

## Files

- [includes/class-rest-controller.php:473](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L473)
```php
\apply_filters( 'microsub_timeline_mark_unread', null, $channel, $entries, $user_id )
```



[← All Hooks](Hooks)
