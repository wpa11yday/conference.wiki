
Which image types are considered valid image file extensions.

## Auto-generated Example

```php
add_filter(
   'cmb2_valid_img_types',
    function( array $valid_types ) {
        // Your code here.
        return $valid_types;
    }
);
```

## Parameters

- *`array`* `$valid_types` The valid image file extensions.

## Files

- [src/inc/cmb2/includes/types/CMB2_Type_File_Base.php:45](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/types/CMB2_Type_File_Base.php#L45)
```php
apply_filters( 'cmb2_valid_img_types', $valid_types )
```



[← All Hooks](Hooks)
