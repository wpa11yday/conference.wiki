
Filter the prepared CMB2 item response.

## Auto-generated Example

```php
add_filter(
   'cmb2_rest_prepare',
    function(
        mixed $data,
        object $request,
        object $cmb2_endpoints
    ) {
        // Your code here.
        return $data;
    },
    10,
    3
);
```

## Parameters

- *`mixed`* `$data` Prepared data
- *`object`* `$request` The WP_REST_Request object
- *`object`* `$cmb2_endpoints` This endpoints object

## Files

- [src/inc/cmb2/includes/rest-api/CMB2_REST_Controller.php:240](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/rest-api/CMB2_REST_Controller.php#L240)
```php
apply_filters( 'cmb2_rest_prepare', rest_ensure_response( $data ), $this->request, $this )
```



[← All Hooks](Hooks)
