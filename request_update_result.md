## Auto-generated Example

```php
add_filter(
   'request_update_result',
    function(
        $update,
        $httpResult
    ) {
        // Your code here.
        return $update;
    },
    10,
    2
);
```

## Parameters

- `$update`
- `$httpResult`

## Files

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:344](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L344)
```php
apply_filters($this->getUniqueName('request_update_result'), $update, $httpResult)
```



[← All Hooks](Hooks)
