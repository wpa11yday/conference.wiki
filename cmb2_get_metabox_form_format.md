## Auto-generated Example

```php
add_filter(
   'cmb2_get_metabox_form_format',
    function(
        $form_format,
        $object_id,
        $cmb
    ) {
        // Your code here.
        return $form_format;
    },
    10,
    3
);
```

## Parameters

- `$form_format`
- `$object_id`
- `$cmb`

## Files

- [src/inc/cmb2/includes/helper-functions.php:339](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/helper-functions.php#L339)
```php
apply_filters( 'cmb2_get_metabox_form_format', $args['form_format'], $object_id, $cmb )
```



[← All Hooks](Hooks)
