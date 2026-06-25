
Filter the CMB location url.

## Auto-generated Example

```php
add_filter(
   'cmb2_meta_box_url',
    function(
        string $cmb2_url,
        CMB2_VERSION
    ) {
        // Your code here.
        return $cmb2_url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$cmb2_url` Currently registered url.
- `CMB2_VERSION`

## Files

- [src/inc/cmb2/includes/CMB2_Utils.php:348](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Utils.php#L348)
```php
apply_filters( 'cmb2_meta_box_url', $cmb2_url, CMB2_VERSION )
```



[← All Hooks](Hooks)
