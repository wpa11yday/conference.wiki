
Filters whether to trigger an error for deprecated arguments. This is a WP core filter.

## Auto-generated Example

```php
add_filter(
   'deprecated_argument_trigger_error',
    function( bool $trigger ) {
        // Your code here.
        return $trigger;
    }
);
```

## Parameters

- *`bool`* `$trigger` Whether to trigger the error for deprecated arguments. Default true.

## Files

- [src/inc/cmb2/includes/CMB2_Base.php:454](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Base.php#L454)
```php
apply_filters( 'deprecated_argument_trigger_error', true )
```



[← All Hooks](Hooks)
