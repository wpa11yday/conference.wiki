
Globally filter row classes

## Auto-generated Example

```php
add_filter(
   'cmb2_row_classes',
    function(
        string $classes,
        CMB2_Field object
    ) {
        // Your code here.
        return $classes;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$classes` Space-separated list of row classes
- *`CMB2_Field`* `object` $field   This field object

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1028](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1028)
```php
apply_filters( 'cmb2_row_classes', implode( ' ', $classes ), $this )
```



[← All Hooks](Hooks)
