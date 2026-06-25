
Fires on the admin side when CMB2 is included/loaded.

In most cases, this should be used to add metaboxes. See example-functions.php

## Auto-generated Example

```php
add_action(
   'cmb2_admin_init',
    function() {
        // Your code here.
    }
);
```

## Files

- [src/inc/cmb2/bootstrap.php:26](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/bootstrap.php#L26)
```php
do_action( 'cmb2_admin_init' )
```



[← All Hooks](Hooks)
