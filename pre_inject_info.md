## Auto-generated Example

```php
add_filter(
   'pre_inject_info',
    function( $pluginInfo ) {
        // Your code here.
        return $pluginInfo;
    }
);
```

## Parameters

- `$pluginInfo`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php:196](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/UpdateChecker.php#L196)
```php
apply_filters($this->getUniqueName('pre_inject_info'), $pluginInfo)
```



[← All Hooks](Hooks)
