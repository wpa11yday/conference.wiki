
Filter whether to override removing of meta value.

The dynamic portion of the hook, $a['field_id'], refers to the current
field id paramater. Returning a non-null value
will effectively short-circuit the function.


'type'     : Current object type
'id'       : Current object ID
'field_id' : Current Field ID
'repeat'   : Whether current field is repeatable
'single'   : Whether to save as a
single meta value

## Auto-generated Example

```php
add_filter(
   'field_id',
    function(
        null|bool $delete,
        array $args,
        array $field_args,
        CMB2_Field object
    ) {
        // Your code here.
        return $delete;
    },
    10,
    4
);
```

## Parameters

- *`null|bool`* `$delete` Whether to allow metadata deletion of the given type.
- *`array`* `$args` Array of data about current field including:
- *`array`* `$field_args` All field arguments
- *`CMB2_Field`* `object` $field This field object

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:287](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L287)
```php
apply_filters( "cmb2_override_{$a['field_id']}_meta_value", $data, $this->object_id, $a, $this )
```

- [src/inc/cmb2/includes/CMB2_Field.php:355](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L355)
```php
apply_filters( "cmb2_override_{$a['field_id']}_meta_save", $override, $a, $this->args(), $this )
```

- [src/inc/cmb2/includes/CMB2_Field.php:432](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L432)
```php
apply_filters( "cmb2_override_{$a['field_id']}_meta_remove", $override, $a, $this->args(), $this )
```



[← All Hooks](Hooks)
