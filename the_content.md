## Auto-generated Example

```php
/**
 * Callback function for the 'the_content' filter.
 *
 * @param mixed $post_content 
 * @return mixed The filtered value.
 */
function my_the_content_callback( $post_content ) {
    // Your code here.
    return $post_content;
}
add_filter( 'the_content', 'my_the_content_callback' );
```

## Parameters

- `$post_content`

## Files

- [includes/class-utils.php:102](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-utils.php#L102)
```php
\apply_filters( 'the_content', $post->post_content )
```



[← All Hooks](Hooks)
