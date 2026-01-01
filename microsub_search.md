## Auto-generated Example

```php
/**
 * Callback function for the 'microsub_search' filter.
 *
 * @param mixed $ret 
 * @param mixed $query 
 * @param mixed $user_id 
 * @return mixed The filtered value.
 */
function my_microsub_search_callback( $ret, $query, $user_id ) {
    // Your code here.
    return $ret;
}
add_filter( 'microsub_search', 'my_microsub_search_callback', 10, 3 );
```

## Parameters

- `$ret`
- `$query`
- `$user_id`

## Files

- [includes/class-rest-controller.php:731](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L731)
```php
\apply_filters( 'microsub_search', null, $query, $user_id )
```



[← All Hooks](Hooks)
