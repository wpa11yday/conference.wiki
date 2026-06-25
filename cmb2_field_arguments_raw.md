
Filtering the CMB2 Field arguments once merged with the defaults, but before further processing.

## Auto-generated Example

```php
add_filter(
   'cmb2_field_arguments_raw',
    function(
        array $args,
        CMB2_Field object
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$args` Metabox field config array defaults.
- *`CMB2_Field`* `object` $field This field object.

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1378](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1378)
```php
apply_filters( 'cmb2_field_arguments_raw', $args, $this )
```



[← All Hooks](Hooks)
