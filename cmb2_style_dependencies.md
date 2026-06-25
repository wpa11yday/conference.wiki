
Filters the registered style dependencies for the cmb2 stylesheet.

## Auto-generated Example

```php
add_filter(
   'cmb2_style_dependencies',
    function( array $dependencies ) {
        // Your code here.
        return $dependencies;
    }
);
```

## Parameters

- *`array`* `$dependencies` The registered style dependencies for the cmb2 stylesheet.

## Files

- [src/inc/cmb2/includes/CMB2_Hookup.php:270](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Hookup.php#L270)
```php
apply_filters( 'cmb2_style_dependencies', array() )
```



[← All Hooks](Hooks)
