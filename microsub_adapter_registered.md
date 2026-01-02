
Fires when an adapter is registered.

## Auto-generated Example

```php
/**
 * Fires when an adapter is registered.
 *
 * @param Microsub\Adapter $this 
 */
function my_microsub_adapter_registered_callback( Microsub\Adapter $this ) {
    // Your code here.
}
add_action( 'microsub_adapter_registered', 'my_microsub_adapter_registered_callback' );
```

## Parameters

- *`Microsub\Adapter`* `$this` The adapter instance.

## Files

- [includes/class-adapter.php:103](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-adapter.php#L103)
```php
\do_action( 'microsub_adapter_registered', $this )
```



[← All Hooks](Hooks)
