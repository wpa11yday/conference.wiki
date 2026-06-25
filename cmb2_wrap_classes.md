
Globally filter box wrap classes

## Auto-generated Example

```php
add_filter(
   'cmb2_wrap_classes',
    function(
        string $classes,
        CMB2 $cmb
    ) {
        // Your code here.
        return $classes;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$classes` Array of classes for the cmb2-wrap.
- *`CMB2`* `$cmb` This CMB2 object.

## Files

- [src/inc/cmb2/includes/CMB2.php:371](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2.php#L371)
```php
apply_filters( 'cmb2_wrap_classes', $classes, $this )
```



[← All Hooks](Hooks)
