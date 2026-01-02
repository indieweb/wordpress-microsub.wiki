
Filters the jf2 formatted entry for a post.

## Auto-generated Example

```php
/**
 * Filters the jf2 formatted entry for a post.
 *
 * @param array   $jf2 
 * @param WP_Post $post 
 * @return array The filtered value.
 */
function my_microsub_post_to_jf2_callback( array $jf2, WP_Post $post ) {
    // Your code here.
    return $jf2;
}
add_filter( 'microsub_post_to_jf2', 'my_microsub_post_to_jf2_callback', 10, 2 );
```

## Parameters

- *`array`* `$jf2` The jf2 entry.
- *`WP_Post`* `$post` The original post.

## Files

- [includes/class-utils.php:149](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-utils.php#L149)
```php
\apply_filters( 'microsub_post_to_jf2', $jf2, $post )
```



[← All Hooks](Hooks)
