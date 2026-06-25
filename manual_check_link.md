## Auto-generated Example

```php
add_filter(
   'manual_check_link',
    function( string $check_for_updates ) {
        // Your code here.
        return $check_for_updates;
    }
);
```

## Parameters

- *`string`* `$check_for_updates`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php:128](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php#L128)
```php
apply_filters(
					$this->updateChecker->getUniqueName('manual_check_link'),
					__('Check for updates', 'plugin-update-checker')
				)
```



[← All Hooks](Hooks)
