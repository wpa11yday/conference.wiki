
Filter the CMB2 Field defaults.

## Auto-generated Example

```php
add_filter(
   'cmb2_field_defaults',
    function(
        array $defaults,
        string $id,
        string $type,
        CMB2_Field object
    ) {
        // Your code here.
        return $defaults;
    },
    10,
    4
);
```

## Parameters

- *`array`* `$defaults` Metabox field config array defaults.
- *`string`* `$id` Field id for the current field to allow for selective filtering.
- *`string`* `$type` Field type for the current field to allow for selective filtering.
- *`CMB2_Field`* `object` $field    This field object.

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1366](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1366)
```php
apply_filters( 'cmb2_field_defaults', $defaults, $args['id'], $args['type'], $this )
```



[← All Hooks](Hooks)
