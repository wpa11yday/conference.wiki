
By default, 'text_url' and 'text' fields get table-like styling

## Auto-generated Example

```php
add_filter(
   'cmb2_repeat_table_row_types',
    function( array array ) {
        // Your code here.
        return array;
    }
);
```

## Parameters

- *`array`* `array` $field_types The types of fields which should get the 'table-layout' class Other variable names: `$string_list`

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:990](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L990)
```php
apply_filters( 'cmb2_repeat_table_row_types', array(
			'text_url',
			'text',
		) )
```



[← All Hooks](Hooks)
