## Auto-generated Example

```php
add_filter(
   'cmb2_default_filter',
    function(
        $default,
        $this
    ) {
        // Your code here.
        return $default;
    },
    10,
    2
);
```

## Parameters

- `$default` Other variable names: `$args['default']`
- `$this`

## Files

- [src/inc/cmb2/includes/CMB2_Field.php:1336](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1336)
```php
apply_filters( 'cmb2_default_filter', $default, $this )
```

- [src/inc/cmb2/includes/CMB2_Field.php:1343](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Field.php#L1343)
```php
apply_filters( 'cmb2_default_filter', $this->args['default'], $this )
```



[← All Hooks](Hooks)
