
Filters the jf2 formatted entry.

## Auto-generated Example

```php
/**
 * Filters the jf2 formatted entry.
 *
 * @param array $jf2 
 * @param array $item 
 * @return array The filtered value.
 */
function my_microsub_to_jf2_callback( array $jf2, array $item ) {
    // Your code here.
    return $jf2;
}
add_filter( 'microsub_to_jf2', 'my_microsub_to_jf2_callback', 10, 2 );
```

## Parameters

- *`array`* `$jf2` The jf2 entry.
- *`array`* `$item` The original item.

## Files

- [includes/class-adapter.php:504](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/class-adapter.php#L504)
```php
\apply_filters( 'microsub_to_jf2', $jf2, $item )
```



[← All Hooks](Hooks)
