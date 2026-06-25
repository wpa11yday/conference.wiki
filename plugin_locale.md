## Auto-generated Example

```php
add_filter(
   'plugin_locale',
    function(
        $function_exists_determine_locale_get_locale,
        string $cmb2
    ) {
        // Your code here.
        return $function_exists_determine_locale_get_locale;
    },
    10,
    2
);
```

## Parameters

- `$function_exists_determine_locale_get_locale` Other variable names: `$function_exists_get_user_locale_get_locale`
- *`string`* `$cmb2` Other variable names: `$domain`

## Files

- [src/inc/cmb2/init.php:186](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/init.php#L186)
```php
apply_filters( 'plugin_locale', function_exists( 'determine_locale' ) ? determine_locale() : get_locale(), 'cmb2' )
```

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:115](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L115)
```php
apply_filters(
				'plugin_locale',
				(is_admin() && function_exists('get_user_locale')) ? get_user_locale() : get_locale(),
				$domain
			)
```



[← All Hooks](Hooks)
