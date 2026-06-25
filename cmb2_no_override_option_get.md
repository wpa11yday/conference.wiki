## Auto-generated Example

```php
add_filter(
   'cmb2_no_override_option_get',
    function(
        string $cmb2_no_override_option_get,
        $default,
        $this = null
    ) {
        // Your code here.
        return $cmb2_no_override_option_get;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$cmb2_no_override_option_get`
- `$default`
- `$this`

## Files

- [src/inc/cmb2/includes/CMB2_Options.php:217](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Options.php#L217)
```php
apply_filters( "cmb2_override_option_get_{$this->key}", 'cmb2_no_override_option_get', $default, $this )
```



[← All Hooks](Hooks)
