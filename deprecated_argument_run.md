
Fires when a deprecated argument is called. This is a WP core action.

## Auto-generated Example

```php
add_action(
   'deprecated_argument_run',
    function(
        string $function,
        string $message,
        string $version
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`string`* `$function` The function that was called.
- *`string`* `$message` A message regarding the change.
- *`string`* `$version` The version of CMB2 that deprecated the argument used.

## Files

- [src/inc/cmb2/includes/CMB2_Base.php:445](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Base.php#L445)
```php
do_action( 'deprecated_argument_run', $function, $message, $version )
```



[← All Hooks](Hooks)
