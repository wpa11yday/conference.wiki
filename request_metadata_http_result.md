## Auto-generated Example

```php
add_filter(
   'request_metadata_http_result',
    function(
        $result,
        string $url,
        $options
    ) {
        // Your code here.
        return $result;
    },
    10,
    3
);
```

## Parameters

- `$result`
- *`string`* `$url`
- `$options`

## Files

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:678](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L678)
```php
apply_filters($this->getUniqueName('request_metadata_http_result'), $result, $url, $options)
```



[← All Hooks](Hooks)
