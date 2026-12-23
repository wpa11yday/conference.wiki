## Auto-generated Example

```php
add_filter(
   'request_info_result',
    function(
        $pluginInfo,
        $result
    ) {
        // Your code here.
        return $pluginInfo;
    },
    10,
    2
);
```

## Parameters

- `$pluginInfo` Other variable names: `$info`
- `$result` Other variable names: `$ret`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php:149](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php#L149)
```php
apply_filters($this->getUniqueName('request_info_result'), $pluginInfo, $result)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php:110](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php#L110)
```php
apply_filters($this->getUniqueName('request_info_result'), $info, null)
```



[← All Hooks](Hooks)
