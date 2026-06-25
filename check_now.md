## Auto-generated Example

```php
add_filter(
   'check_now',
    function(
        $shouldCheck,
        $get_last_check,
        $checkPeriod
    ) {
        // Your code here.
        return $shouldCheck;
    },
    10,
    3
);
```

## Parameters

- `$shouldCheck`
- `$get_last_check`
- `$checkPeriod`

## Files

- [src/plugin-update-checker/Puc/v5p2/Scheduler.php:184](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Scheduler.php#L184)
```php
apply_filters(
				$this->updateChecker->getUniqueName('check_now'),
				$shouldCheck,
				$state->getLastCheck(),
				$this->checkPeriod
			)
```



[← All Hooks](Hooks)
