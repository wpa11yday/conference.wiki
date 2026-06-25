
By default, no special permissions needed.

## Auto-generated Example

```php
add_filter(
   'cmb2_api_get_boxes_permissions_check',
    function(
        bool $can_access,
        object $controller
    ) {
        // Your code here.
        return $can_access;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$can_access` Whether this CMB2 endpoint can be accessed.
- *`object`* `$controller` This CMB2_REST_Controller object.

## Files

- [src/inc/cmb2/includes/rest-api/CMB2_REST_Controller_Boxes.php:106](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/rest-api/CMB2_REST_Controller_Boxes.php#L106)
```php
apply_filters( 'cmb2_api_get_boxes_permissions_check', true, $this )
```



[← All Hooks](Hooks)
