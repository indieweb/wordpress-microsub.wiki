
Filters the Microsub endpoint URL.

## Auto-generated Example

```php
/**
 * Filters the Microsub endpoint URL.
 *
 * @param string $endpoint 
 * @return string The filtered value.
 */
function my_microsub_endpoint_callback( string $endpoint ) {
    // Your code here.
    return $endpoint;
}
add_filter( 'microsub_endpoint', 'my_microsub_endpoint_callback' );
```

## Parameters

- *`string`* `$endpoint` The Microsub endpoint URL.

## Files

- [includes/class-microsub.php:144](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-microsub.php#L144)
```php
\apply_filters( 'microsub_endpoint', \rest_url( 'microsub/1.0/endpoint' ) )
```



[← All Hooks](Hooks)
