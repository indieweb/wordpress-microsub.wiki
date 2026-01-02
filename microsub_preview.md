## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_preview' filter.
 *
 * @param mixed $ret 
 * @param string $url 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_preview_callback( $ret, string $url, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_preview', 'my_microsub_preview_callback', 10, 3 );
```

## Parameters

- `$ret`
- *`string`* `$url`
- `$user_id`

## Files

- [includes/class-rest-controller.php:750](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L750)
```php
\apply_filters( 'microsub_preview', null, $url, $user_id )
```



[← All Hooks](Hooks)
