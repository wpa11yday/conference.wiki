## Auto-generated Example

```php
add_filter(
   'pre_inject_update',
    function( $update ) {
        // Your code here.
        return $update;
    }
);
```

## Parameters

- `$update`

## Files

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:537](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L537)
```php
apply_filters($this->getUniqueName('pre_inject_update'), $update)
```



[← All Hooks](Hooks)
