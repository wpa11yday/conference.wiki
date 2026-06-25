## Auto-generated Example

```php
add_filter(
   'view_details_link',
    function( string $view_details ) {
        // Your code here.
        return $view_details;
    }
);
```

## Parameters

- *`string`* `$view_details`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php:56](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php#L56)
```php
apply_filters($this->updateChecker->getUniqueName('view_details_link'), __('View details'))
```



[← All Hooks](Hooks)
