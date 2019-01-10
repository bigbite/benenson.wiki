## Actions
### benenson_after_body_open_tag
This hook is called straight after the opening `<body>` within Benenson's `header.php` file.

##### Example
```php
<?php
add_action( 'benenson_after_body_open_tag', function() {
	// ...
} );
?>
```

## Filters
* [benenson_mobile_nav_attrs](#benenson_mobile_nav_attrs)
* [benenson_kses_allowed_html](#benenson_kses_allowed_html)
* [benenson_add_a11y_to_tables](#benenson_add_a11y_to_tables)
* [benenson_add_async_handlers](#benenson_add_async_handlers)
* [benenson_option_{$name}](#benenson_option_name)
* [benenson_disable_emoji](#benenson_disable_emoji)
* [benenson_menu_link_attributes_ids](#benenson_menu_link_attributes_ids)
* [benenson_polyfill_js](#benenson_polyfill_js)
* [benenson_bugsnag_development_domains](#benenson_bugsnag_development_domains)
* [benenson_bugsnag_staging_domains](#benenson_bugsnag_staging_domains)
* [benenson_disable_rest_api](#benenson_disable_rest_api)
* [benenson_disable_rest_api_json_error](#benenson_disable_rest_api_json_error)
* [benenson_display_author](#benenson_display_author)

### benenson_mobile_nav_attrs
Filters the HTML attributes applied to a menu item's anchor element.

##### Arguments
* *`array`* __`$attrs`__ Array of attributes to be added to the navigation `<a>` tag.
* *`WP_Post`* __`$item`__ Menu item data object.
* *`stdClass`* __`$args`__ An object of `wp_nav_menu()` arguments.
* *`integer`* __`$depth`__ Depth of menu item. Used for padding.

##### Example
```php
<?php
add_filter( 'benenson_mobile_nav_attrs' function( $attrs, $item, $args, $depth ) {
	// ...
} );
?>
```

### benenson_kses_allowed_html
Sets which elements and attributes are allowed by [wp_kses_post](https://codex.wordpress.org/Function_Reference/wp_kses_post).

##### Arguments
* *`array`* __`$allowed`__ Array of allowed html and attributes.

##### Example
```php
<?php
add_filter( 'benenson_kses_allowed_html' function( $allowed ) {
	$allowed['section']['aria-label'] = true;
	$allowed['section']['role']       = true;
	
	return $allowed;
} );
?>
```

### benenson_add_a11y_to_tables
Sets whether accessibility `role` attributes should be added to tables within post content.

##### Arguments
* *`boolean`* __`$apply`__ Whether attributes should be added.

##### Example
```php
<?php add_filter( 'benenson_add_a11y_to_tables' '__return_true' ); ?>
```

### benenson_add_async_handlers
Adds async to scripts with one of the provided script handle names as defined by their wp_enqueue/register_script handler.

##### Arguments
* *array* __$handlers__ List of handlers to add `async` to.

##### Example
```php
<?php
add_filter( 'benenson_add_async_handlers', function( $handlers ) {
	$handlers[] = 'my-async-script';
	
	return $handlers;
} );
?>
```

### benenson_option_{$name}
Allows for filtering of a Benenson theme option.

*[See list of available theme options](https://github.com/bigbitecreative/benenson/wiki/Theme-Options)*
##### Arguments
* *`mixed`* __$option__  Value of the given option.
* *`mixed`* __$default__ Default value of the given option.
* *`string`* __$name__ Name of the given option.

##### Example
```php
<?php
add_filter( 'benenson_option__logo', function( $option ) {
	if ( empty( $option ) ) {
		return 'my-logo.png';
	}
	
	return $option;
} );
?>
```

### benenson_disable_emoji
Allows for disabling of emojis on the site.

##### Arguments
* *`boolean`* __`$disable`__ Whether to disable emojis.

##### Example
```php
<?php add_filter( 'benenson_disable_emoji' '__return_true' ); ?>
```

### benenson_menu_link_attributes_ids
Provides a list of menu IDs have classes applied to within menu item links.

##### Arguments
* *`array`* __`$menu_ids`__ List of menu_ids that should have class applied to.

##### Example
```php
<?php
add_filter( 'benenson_menu_link_attributes_ids' function( $menu_ids ) {
	return [
		'my-menu-id',
		'category-menu',
        ];
} );
?>
```

### benenson_polyfill_js
Sets whether JavaScript polyfills should be included and applied.

##### Arguments
* *`boolean`* __`$apply`__ Whether polyfills should be applied.

##### Example
```php
<?php add_filter( 'benenson_polyfill_js' '__return_true' ); ?>
```

### benenson_bugsnag_development_domains
Provides a list of domains that are part of the development stage. If BugSnag is enabled when an error occurs on a matching domain, stage will be set to `development`.

##### Arguments
* *`array`* __`$domains`__ List of domains or tlds that are part of the development stage.

##### Example
```php
<?php add_filter( 'benenson_bugsnag_development_domains' [ 'my-website.site' ] ); ?>
```

### benenson_bugsnag_staging_domains
Provides a list of domains that are part of the staging stage. If BugSnag is enabled when an error occurs on a matching domain, stage will be set to `staging`.

##### Arguments
* *`array`* __`$domains`__ List of domains or tlds that are part of the staging stage.

##### Example
```php
<?php add_filter( 'benenson_bugsnag_staging_domains' [ 'staging.my-site.com' ] ); ?>
```

### benenson_disable_rest_api
Sets whether to disable the REST API for users that are **not** logged in.

##### Arguments
* *`boolean`* __`$disabled`__ Whether to disable the REST API.

##### Example
```php
<?php add_filter( 'benenson_disable_rest_api' '__return_true' ); ?>
```

### benenson_disable_rest_api_json_error
Sets whether the disabled REST API should respond with a JSON error. If set to false, a 300 redirection will occur.

##### Arguments
* *`boolean`* __`$show_error`__ Whether to display a JSON error.

##### Example
```php
<?php add_filter( 'benenson_disable_rest_api_json_error' '__return_true' ); ?>
```

### benenson_display_author
Enables/disables author information visibility in `single.php`.  

##### Arguments
* *`boolean`* __`$show_author`__ Whether to display the author name. Default `false`.

##### Example
```php
<?php add_filter( 'benenson_display_author', '__return_true' ); ?>
```