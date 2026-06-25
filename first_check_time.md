## Auto-generated Example

```php
add_filter(
   'first_check_time',
    function( $firstCheckTime ) {
        // Your code here.
        return $firstCheckTime;
    }
);
```

## Parameters

- `$firstCheckTime`

## Files

- [src/plugin-update-checker/Puc/v5p2/Scheduler.php:68](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Scheduler.php#L68)
```php
apply_filters(
						$this->updateChecker->getUniqueName('first_check_time'),
						$firstCheckTime
					)
```



[← All Hooks](Hooks)
