## Auto-generated Example

```php
add_filter(
   'oembed_ttl',
    function(
        DAY_IN_SECONDS,
        string $value,
        array $array,
        int $int
    ) {
        // Your code here.
        return DAY_IN_SECONDS;
    },
    10,
    4
);
```

## Parameters

- `DAY_IN_SECONDS`
- *`string`* `$value`
- *`array`* `$array`
- *`int`* `$int`

## Files

- [src/inc/cmb2/includes/CMB2_Ajax.php:294](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Ajax.php#L294)
```php
apply_filters( 'oembed_ttl', DAY_IN_SECONDS, '', array(), 0 )
```



[← All Hooks](Hooks)
