
Filter the CMB2 Field arguments after processing.

## Auto-generated Example

```php
add_filter(
   'cmb2_field_arguments',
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

- *`array`* `$args` Metabox field config array after processing.
- *`CMB2_Field`* `object` $field This field object.

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1425](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1425)
```php
apply_filters( 'cmb2_field_arguments', $args, $this )
```



[← All Hooks](Hooks)
