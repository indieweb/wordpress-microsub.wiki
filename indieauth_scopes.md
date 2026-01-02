
Filters the current token scopes.

IndieAuth plugin should hook into this to provide scopes.

## Auto-generated Example

```php
/**
 * Filters the current token scopes.
 * 
 * IndieAuth plugin should hook into this to provide scopes.
 *
 * @param array $scopes 
 * @return array The filtered value.
 */
function my_indieauth_scopes_callback( array $scopes ) {
    // Your code here.
    return $scopes;
}
add_filter( 'indieauth_scopes', 'my_indieauth_scopes_callback' );
```

## Parameters

- *`array`* `$scopes` Default empty array.

## Files

- [includes/class-rest-controller.php:151](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-rest-controller.php#L151)
```php
\apply_filters( 'indieauth_scopes', array() )
```



[← All Hooks](Hooks)
