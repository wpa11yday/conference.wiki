
Hook after form form has been rendered

Usually `post` (this applies to all post-types).
Could also be `comment`, `user` or `options-page`.

## Auto-generated Example

```php
add_action(
   'cmb2_after_form',
    function(
        array $cmb_id,
        int $object_id,
        string $object_type,
        array $cmb
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`array`* `$cmb_id` The current box ID.
- *`int`* `$object_id` The ID of the current object.
- *`string`* `$object_type` The type of object you are working with.
- *`array`* `$cmb` This CMB2 object.

## Files

- [src/inc/cmb2/includes/CMB2.php:431](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/CMB2.php#L431)
```php
do_action( 'cmb2_after_form', $this->cmb_id, $object_id, $object_type, $this )
```



[← All Hooks](Hooks)
