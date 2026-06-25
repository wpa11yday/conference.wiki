
Filter to determine if metabox should show. Default is true.

## Auto-generated Example

```php
add_filter(
   'cmb2_show_on',
    function(
        array $show,
        mixed $meta_box_args,
        mixed $cmb
    ) {
        // Your code here.
        return $show;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$show` Default is true, show the metabox.
- *`mixed`* `$meta_box_args` Array of the metabox arguments.
- *`mixed`* `$cmb` The CMB2 instance.

## Files

- [src/inc/cmb2/includes/CMB2_Hookup.php:795](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Hookup.php#L795)
```php
apply_filters( 'cmb2_show_on', $show, $this->cmb->meta_box, $this->cmb )
```



[← All Hooks](Hooks)
