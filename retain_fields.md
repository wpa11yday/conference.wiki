## Auto-generated Example

```php
add_filter(
   'retain_fields',
    function( $fields ) {
        // Your code here.
        return $fields;
    }
);
```

## Parameters

- `$fields`

## Files

- [src/plugin-update-checker/Puc/v5p2/Metadata.php:120](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Metadata.php#L120)
```php
apply_filters($this->getPrefixedFilter('retain_fields') . '-' . $from->slug, $fields)
```



[← All Hooks](Hooks)
