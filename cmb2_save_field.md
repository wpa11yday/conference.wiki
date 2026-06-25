
Hooks after save field action.

## Auto-generated Example

```php
add_action(
   'cmb2_save_field',
    function(
        string $field_id,
        bool $updated,
        string $action,
        CMB2_Field object
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`string`* `$field_id` the current field id paramater.
- *`bool`* `$updated` Whether the metadata update action occurred.
- *`string`* `$action` Action performed. Could be "repeatable", "updated", or "removed".
- *`CMB2_Field`* `object` $field    This field object

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:593](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L593)
```php
do_action( 'cmb2_save_field', $field_id, $updated, $action, $this )
```



[← All Hooks](Hooks)
