
Filters the list of registered adapters.

## Auto-generated Example

```php
/**
 * Filters the list of registered adapters.
 *
 * @param array $adapters 
 * @return array The filtered value.
 */
function my_microsub_adapters_callback( array $adapters ) {
    // Your code here.
    return $adapters;
}
add_filter( 'microsub_adapters', 'my_microsub_adapters_callback' );
```

## Parameters

- *`array`* `$adapters` Array of registered adapters.

## Files

- [microsub.php:93](https://github.com/pfefferle/wordpress-microsub/blob/main/microsub.php#L93)
```php
\apply_filters( 'microsub_adapters', array() )
```



[← All Hooks](Hooks)
