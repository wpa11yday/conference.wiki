## Auto-generated Example

```php
add_filter(
   'cmb2_no_override_option_save',
    function(
        string $cmb2_no_override_option_save,
        $options,
        $this = null
    ) {
        // Your code here.
        return $cmb2_no_override_option_save;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$cmb2_no_override_option_save`
- `$options`
- `$this`

## Files

- [src/inc/cmb2/includes/CMB2_Options.php:178](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Options.php#L178)
```php
apply_filters( "cmb2_override_option_save_{$this->key}", 'cmb2_no_override_option_save', $this->options, $this )
```



[← All Hooks](Hooks)
