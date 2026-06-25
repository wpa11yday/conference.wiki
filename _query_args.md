## Auto-generated Example

```php
add_filter(
   '_query_args',
    function( $queryArgs ) {
        // Your code here.
        return $queryArgs;
    }
);
```

## Parameters

- `$queryArgs`

## Files

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:659](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L659)
```php
apply_filters($this->getUniqueName($filterRoot . '_query_args'), $queryArgs)
```



[← All Hooks](Hooks)
