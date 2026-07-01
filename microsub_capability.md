
Filters the capability required to use Microsub without IndieAuth-provided scopes.

## Auto-generated Example

```php
/**
 * Filters the capability required to use Microsub without IndieAuth-provided scopes.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_microsub_capability_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'microsub_capability', 'my_microsub_capability_callback' );
```

## Parameters

- *`string`* `string` $capability The required capability. Default 'edit_posts'. Other variable names: `$edit_posts`

## Files

- [includes/class-rest-controller.php:163](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L163)
```php
\apply_filters( 'microsub_capability', 'edit_posts' )
```



[← All Hooks](Hooks)
