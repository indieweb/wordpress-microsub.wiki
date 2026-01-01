
Filter to register dashboard RSS feeds with Microsub.

Plugins can use this to expose their dashboard RSS widgets.

## Example

add_filter( 'microsub_dashboard_feeds', function( $feeds ) {
$feeds[] = array(
'id'   => 'my_plugin_news',
'name' => __( 'My Plugin News', 'my-plugin' ),
'url'  => 'https://example.com/feed/',
);
return $feeds;
} );

## Parameters

- *`array`* `array` $feeds Array of feeds, each with 'id', 'name', and 'url' keys. Other variable names: `$array`

## Files

- [includes/adapters/class-wordpress.php:447](https://github.com/pfefferle/wordpress-microsub/blob/main/includes/adapters/class-wordpress.php#L447)
```php
\apply_filters( 'microsub_dashboard_feeds', array() )
```



[← All Hooks](Hooks)
