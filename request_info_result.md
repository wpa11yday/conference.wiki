## Auto-generated Example

```php
add_filter(
   'request_info_result',
    function(
        $info,
        $ret
    ) {
        // Your code here.
        return $info;
    },
    10,
    2
);
```

## Parameters

- `$info` Other variable names: `$pluginInfo`
- `$ret` Other variable names: `$result`

## Files

- [src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php:110](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php#L110)
```php
apply_filters($this->getUniqueName('request_info_result'), $info, null)
```

- [src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php:149](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php#L149)
```php
apply_filters($this->getUniqueName('request_info_result'), $pluginInfo, $result)
```



[← All Hooks](Hooks)
