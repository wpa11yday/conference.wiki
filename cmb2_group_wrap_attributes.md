
Allow for adding additional HTML attributes to a group wrapper.

The attributes will be an array of key => value pairs for each attribute.

## Auto-generated Example

```php
add_filter(
   'cmb2_group_wrap_attributes',
    function(
        string $group_wrap_attributes,
        CMB2_Field $field_group
    ) {
        // Your code here.
        return $group_wrap_attributes;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$group_wrap_attributes` Current attributes array.
- *`CMB2_Field`* `$field_group` The group CMB2_Field object.

## Files

- [src/inc/cmb2/includes/CMB2.php:581](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2.php#L581)
```php
apply_filters( 'cmb2_group_wrap_attributes', $group_wrap_attributes, $field_group )
```



[← All Hooks](Hooks)
