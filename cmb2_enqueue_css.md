
Filter to determine if CMB2'S css should be enqueued.

## Auto-generated Example

```php
add_filter(
   'cmb2_enqueue_css',
    function( bool $enqueue_css ) {
        // Your code here.
        return $enqueue_css;
    }
);
```

## Parameters

- *`bool`* `$enqueue_css` Default is true.

## Files

- [src/inc/cmb2/includes/CMB2_Hookup.php:1011](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Hookup.php#L1011)
```php
apply_filters( 'cmb2_enqueue_css', true )
```



[← All Hooks](Hooks)
