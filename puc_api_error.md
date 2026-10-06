## Auto-generated Example

```php
add_action(
   'puc_api_error',
    function(
        $new_wp_error,
        $result = null,
        string $url = null,
        $slug = null
    ) {
        // Your code here.
    }
);
```

## Parameters

- `$new_wp_error` Other variable names: `$valid`, `$status`, `$response`, `$error`
- `$result` Other variable names: `$ret`, `$response`
- *`string`* `$url` Other variable names: `$ret`
- `$slug`

## Files

- [src/plugin-update-checker/Puc/v5p2/Metadata.php:46](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Metadata.php#L46)
```php
do_action('puc_api_error', new WP_Error('puc-invalid-json', $errorMessage))
```

- [src/plugin-update-checker/Puc/v5p2/Metadata.php:54](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Metadata.php#L54)
```php
do_action('puc_api_error', $valid)
```

- [src/plugin-update-checker/Puc/v5p2/UpdateChecker.php:689](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/UpdateChecker.php#L689)
```php
do_action('puc_api_error', $status, $result, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/GitHubApi.php:261](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/GitHubApi.php#L261)
```php
do_action('puc_api_error', $response, null, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/GitHubApi.php:276](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/GitHubApi.php#L276)
```php
do_action('puc_api_error', $error, $response, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php:66](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/PluginUpdateChecker.php#L66)
```php
do_action(
					'puc_api_error',
					new \WP_Error(
						'puc-no-update-source',
						'Could not retrieve version information from the repository. '
						. 'This usually means that the update checker either can\'t connect '
						. 'to the repository or it\'s configured incorrectly.'
					),
					null, null, $this->slug
				)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/GitLabApi.php:270](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/GitLabApi.php#L270)
```php
do_action('puc_api_error', $response, null, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/GitLabApi.php:284](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/GitLabApi.php#L284)
```php
do_action('puc_api_error', $error, $response, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/BitBucketApi.php:219](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/BitBucketApi.php#L219)
```php
do_action('puc_api_error', $response, null, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/BitBucketApi.php:240](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/BitBucketApi.php#L240)
```php
do_action('puc_api_error', $error, $response, $url, $this->slug)
```

- [src/plugin-update-checker/Puc/v5p2/Vcs/ThemeUpdateChecker.php:45](https://github.com/wpa11yday/conference/blob/main/src/plugin-update-checker/Puc/v5p2/Vcs/ThemeUpdateChecker.php#L45)
```php
do_action(
					'puc_api_error',
					new \WP_Error(
						'puc-no-update-source',
						'Could not retrieve version information from the repository. '
						. 'This usually means that the update checker either can\'t connect '
						. 'to the repository or it\'s configured incorrectly.'
					),
					null, null, $this->slug
				)
```



[← All Hooks](Hooks)
