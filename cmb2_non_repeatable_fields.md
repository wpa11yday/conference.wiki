
Filter field types that are non-repeatable.

Note that this does *not* allow overriding the default non-repeatable types.


and not values. The value can be anything, because it is meaningless. Example:
array( 'my_custom_field' => 1 )

## Auto-generated Example

```php
add_filter(
   'cmb2_non_repeatable_fields',
    function( array $fields ) {
        // Your code here.
        return $fields;
    }
);
```

## Parameters

- *`array`* `$fields` Array of fields designated as non-repeatable. Note that the field names are *keys*,

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:665](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L665)
```php
apply_filters( 'cmb2_non_repeatable_fields', array() )
```



[← All Hooks](Hooks)
