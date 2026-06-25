## Auto-generated Example

```php
add_filter(
   'cmb2_all_or_nothing_types',
    function(
        array $string_list,
        $this
    ) {
        // Your code here.
        return $string_list;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$string_list`
- `$this`

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:688](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L688)
```php
apply_filters( 'cmb2_all_or_nothing_types', array(
			'select',
			'radio',
			'radio_inline',
			'taxonomy_select',
			'taxonomy_select_hierarchical',
			'taxonomy_radio',
			'taxonomy_radio_inline',
			'taxonomy_radio_hierarchical',
		), $this )
```



[← All Hooks](Hooks)
