
Filter the value before it is sent to the REST request.

## Auto-generated Example

```php
add_filter(
   'cmb2_get_rest_value',
    function(
        mixed $value,
        CMB2_Field $field
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`mixed`* `$value` The value from CMB2_Field::get_data()
- *`CMB2_Field`* `$field` This field object.

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1068](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1068)
```php
apply_filters( 'cmb2_get_rest_value', $value, $this )
```



[← All Hooks](Hooks)
