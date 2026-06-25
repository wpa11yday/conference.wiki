## Auto-generated Example

```php
add_filter(
   'wpcs_filter_single_session_speakers',
    function(
        $session_speakers_html,
        $ID
    ) {
        // Your code here.
        return $session_speakers_html;
    },
    10,
    2
);
```

## Parameters

- `$session_speakers_html`
- `$ID`

## Files

- [src/templates/session-template.php:27](https://github.com/wpa11yday/conference/blob/main/src/templates/session-template.php#L27)
```php
apply_filters( 'wpcs_filter_single_session_speakers', $session_speakers_html, $session_post->ID )
```



[← All Hooks](Hooks)
