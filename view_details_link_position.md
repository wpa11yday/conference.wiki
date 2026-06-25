## Auto-generated Example

```php
add_filter(
   'view_details_link_position',
    function( string $before ) {
        // Your code here.
        return $before;
    }
);
```

## Parameters

- *`string`* `$before`

## Files

- [src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php:67](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Plugin/Ui.php#L67)
```php
apply_filters(
									$this->updateChecker->getUniqueName('view_details_link_position'),
									'before'
								)
```



[← All Hooks](Hooks)
