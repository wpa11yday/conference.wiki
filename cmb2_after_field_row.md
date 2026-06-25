
Hook after field row ends.

## Auto-generated Example

```php
add_action(
   'cmb2_after_field_row',
    function( CMB2_Field $field ) {
        // Your code here.
    }
);
```

## Parameters

- *`CMB2_Field`* `$field` The current field object.

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:951](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L951)
```php
do_action( 'cmb2_after_field_row', $this )
```



[← All Hooks](Hooks)
