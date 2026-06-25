## Auto-generated Example

```php
add_filter(
   'manual_check_message',
    function(
        $message,
        $status
    ) {
        // Your code here.
        return $message;
    },
    10,
    2
);
```

## Parameters

- `$message`
- `$status`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php:234](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php#L234)
```php
apply_filters(
					$this->updateChecker->getUniqueName('manual_check_message'),
					$message,
					$status
				)
```



[← All Hooks](Hooks)
