
Filter the post.

Allows plugins to filter the post object as returned by `\WP_REST_Controller::get_post()`.

## Auto-generated Example

```php
add_filter(
   'rest_the_post',
    function(
        WP_Post $post_obj = null,
        int|WP_Post $post
    ) {
        // Your code here.
        return null;
    },
    10,
    2
);
```

## Parameters

- *`WP_Post|null`* `$post_obj` The post object as returned by `get_post()`.
- *`int|WP_Post`* `$post` The original value used to obtain the post object.

## Files

- [src/inc/cmb2/includes/shim/WP_REST_Controller.php:537](https://github.com/wpa11yday/conference/blob/main/src/inc/cmb2/includes/shim/WP_REST_Controller.php#L537)
```php
apply_filters( 'rest_the_post', $post_obj, $post )
```



[← All Hooks](Hooks)
