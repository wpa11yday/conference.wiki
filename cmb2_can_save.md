
Filter to determine if metabox is allowed to save.

## Auto-generated Example

```php
add_filter(
   'cmb2_can_save',
    function(
        bool $can_save,
        object $cmb
    ) {
        // Your code here.
        return $can_save;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$can_save` Whether the current metabox can save.
- *`object`* `$cmb` The CMB2 instance.

## Files

- [src/inc/cmb2/includes/CMB2_Hookup.php:954](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2_Hookup.php#L954)
```php
apply_filters( 'cmb2_can_save', $can_save, $this->cmb )
```



[← All Hooks](Hooks)
