
Filter to determine if CMB2'S JS should be enqueued.

## Auto-generated Example

```php
add_filter(
   'cmb2_enqueue_js',
    function( bool $enqueue_js ) {
        // Your code here.
        return $enqueue_js;
    }
);
```

## Parameters

- *`bool`* `$enqueue_js` Default is true.

## Files

- [src/inc/cmb2/includes/CMB2_Hookup.php:1036](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Hookup.php#L1036)
```php
apply_filters( 'cmb2_enqueue_js', true )
```



[← All Hooks](Hooks)
