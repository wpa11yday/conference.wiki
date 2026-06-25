## Auto-generated Example

```php
add_filter(
   'puc_get_vcs_service',
    function(
        $service,
        $host,
        $path,
        $metadataUrl
    ) {
        // Your code here.
        return $service;
    },
    10,
    4
);
```

## Parameters

- `$service`
- `$host`
- `$path`
- `$metadataUrl`

## Files

- [src/plugin-update-checker/Puc/v5p2/PucFactory.php:276](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/PucFactory.php#L276)
```php
apply_filters('puc_get_vcs_service', $service, $host, $path, $metadataUrl)
```



[← All Hooks](Hooks)
