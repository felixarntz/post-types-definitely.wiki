The following functions provide the recommended way to access data which is managed by _Post Types Definitely_. If you don't like to use them, you can of course still continue using the respective WordPress Core methods.

## `wpptd_get_post_meta_values( $id, $single = null, $formatted = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (post ID to retrieve meta values for)
    * `$single` _(optional)_: _null/boolean_ (use _true_ or _false_ to force arrays being returned or no arrays being returned respectively, default is _null_ and it should probably be left that way)
    * `$formatted` _(optional)_: _boolean_ (whether to format the values for outputting them, default is _false_)
* **Return Value:** _array_ (array of meta keys and their values)

This method allows you to retrieve all meta values (registered with _Post Types Definitely_) for a single post. It works almost similar to the WordPress Core function `get_post_meta()` when not specifying a key. A difference is that the `$single` parameter will work on every meta value individually. However, since all the necessary information is already specified from adding the meta field components, this parameter should rarely be used. Leaving it to _null_ allows _Post Types Definitely_ to automatically detect whether this value should be an array or not. If you set the value to _true_, you force every value to be returned as an array while, by setting it to _false_, you don't allow arrays to be returned at all. The parameter is here for compatibility reasons, but you should ignore it. The third parameter of the function provides another improvement which might be useful in some cases: It automatically formats the values for outputting them depending on each field type, for example, a date will be properly formatted (according to the date/time setting in WordPress) or in case of a dropdown value you will receive the value's label instead of the plain value. In some cases this might be a useful utility, but in most cases you will (and should) probably take care of formatting yourself. Formatting is a functionality of _WPDLib_, and you can find more information about it in the [Field Types reference of _WPDLib_](https://github.com/felixarntz/wpdlib/wiki/Field-Types).

### Example:

Let's say, you registered a post type called 'event' with some metaboxes and fields inside it. If there is an event post with the ID 43, you could retrieve all those meta values like so:
```php
$meta_values = wpptd_get_post_meta_values( 43 );
```
If you use this code in a theme or some other plugin where you are not sure that the _Post Types Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
$meta_values = function_exists( 'wpptd_get_post_meta_values' ) ? wpptd_get_post_meta_values( 43 ) : get_post_meta( 43 );
```

## `wpptd_get_post_meta_value( $id, $meta_key, $single = null, $formatted = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (post ID to retrieve a specific meta value for)
    * `$meta_key` _(required)_: _string_ (meta key to retrieve the value for)
    * `$single` _(optional)_: _null/boolean_ (use _true_ or _false_ to force an array being returned or no array being returned respectively, default is _null_ and it should probably be left that way)
    * `$formatted` _(optional)_: _boolean_ (whether to format the value for outputting it, default is _false_)
* **Return Value:** _mixed_ (the meta value for the meta key)

This method allows you to retrieve a single meta value (registered with _Post Types Definitely_) for a single post. It works almost similar to the WordPress Core function `get_post_meta()`. A difference is that the `$single` parameter should rarely be used (i.e. leave it to _null_) - since all the necessary information is already specified from adding the meta field component, _Post Types Definitely_ can automatically detect whether this value should be an array or not. If you set the value to _true_, you force the value to be returned as an array while, by setting it to _false_, you force it to not be an array. The parameter is here for compatibility reasons, but you should ignore it. Like wpptd_get_post_meta_values(), it supports a `$formatted` parameter which controls whether the meta value you should be pre-formatted ready to print it out to the user. As written above, use this feature with caution - in most cases you should take care of formatting option values yourself.

### Example:

Let's say, you registered a post type called 'event' and it contains a field with the slug `start_date` (the field slug is, at the same time, the meta key). If there is an event post with the ID 43, you could retrieve the field's meta value like so:
```php
$start_date = wpptd_get_post_meta_value( 43, 'start_date' );
```
If you use this code in a theme or some other plugin where you are not sure that the _Post Types Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
$start_date = function_exists( 'wpptd_get_post_meta_value' ) ? wpptd_get_post_meta_value( 43, 'start_date' ) : get_post_meta( 43, 'start_date', true /* might be set to false depending on what you need here */ );
```

## `wpptd_get_term_meta_values( $id, $single = null, $formatted = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve meta values for)
    * `$single` _(optional)_: _null/boolean_ (use _true_ or _false_ to force arrays being returned or no arrays being returned respectively, default is _null_ and it should probably be left that way)
    * `$formatted` _(optional)_: _boolean_ (whether to format the values for outputting them, default is _false_)
* **Return Value:** _array_ (array of meta keys and their values)

This method allows you to retrieve all meta values (registered with _Post Types Definitely_) for a single term. It works almost similar to the WordPress Core function `get_term_meta()` when not specifying a key. A difference is that the `$single` parameter will work on every meta value individually. However, since all the necessary information is already specified from adding the meta field components, this parameter should rarely be used. Leaving it to _null_ allows _Post Types Definitely_ to automatically detect whether this value should be an array or not. If you set the value to _true_, you force every value to be returned as an array while, by setting it to _false_, you don't allow arrays to be returned at all. The parameter is here for compatibility reasons, but you should ignore it. The third parameter of the function provides another improvement which might be useful in some cases: It automatically formats the values for outputting them depending on each field type, for example, a date will be properly formatted (according to the date/time setting in WordPress) or in case of a dropdown value you will receive the value's label instead of the plain value. In some cases this might be a useful utility, but in most cases you will (and should) probably take care of formatting yourself. Formatting is a functionality of _WPDLib_, and you can find more information about it in the [Field Types reference of _WPDLib_](https://github.com/felixarntz/wpdlib/wiki/Field-Types).

### Example:

Let's say, you registered a taxonomy called 'event_type' with some metaboxes and fields inside it. If there is an event type term with the ID 65, you could retrieve all those meta values like so:
```php
$meta_values = wpptd_get_term_meta_values( 65 );
```
If you use this code in a theme or some other plugin where you are not sure that the _Post Types Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
$meta_values = function_exists( 'wpptd_get_term_meta_values' ) ? wpptd_get_term_meta_values( 65 ) : get_term_meta( 65 );
```

## `wpptd_get_term_meta_value( $id, $meta_key, $single = null, $formatted = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve a specific meta value for)
    * `$meta_key` _(required)_: _string_ (meta key to retrieve the value for)
    * `$single` _(optional)_: _null/boolean_ (use _true_ or _false_ to force an array being returned or no array being returned respectively, default is _null_ and it should probably be left that way)
    * `$formatted` _(optional)_: _boolean_ (whether to format the value for outputting it, default is _false_)
* **Return Value:** _mixed_ (the meta value for the meta key)

This method allows you to retrieve a single meta value (registered with _Post Types Definitely_) for a single term. It works almost similar to the WordPress Core function `get_term_meta()`. A difference is that the `$single` parameter should rarely be used (i.e. leave it to _null_) - since all the necessary information is already specified from adding the meta field component, _Post Types Definitely_ can automatically detect whether this value should be an array or not. If you set the value to _true_, you force the value to be returned as an array while, by setting it to _false_, you force it to not be an array. The parameter is here for compatibility reasons, but you should ignore it. Like wpptd_get_term_meta_values(), it supports a `$formatted` parameter which controls whether the meta value you should be pre-formatted ready to print it out to the user. As written above, use this feature with caution - in most cases you should take care of formatting option values yourself.

### Example:

Let's say, you registered a taxonomy called 'event_type' and it contains a field with the slug `type_image` (the field slug is, at the same time, the meta key). If there is an event type term with the ID 65, you could retrieve the field's meta value like so:
```php
$type_image = wpptd_get_term_meta_value( 65, 'type_image' );
```
If you use this code in a theme or some other plugin where you are not sure that the _Post Types Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
$type_image = function_exists( 'wpptd_get_term_meta_value' ) ? wpptd_get_term_meta_value( 65, 'type_image' ) : get_post_meta( 65, 'type_image', true /* might be set to false depending on what you need here */ );
```

## `wpptd_get_post_related_posts( $id, $meta_key = '', $post_type = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (post ID to retrieve the related posts for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related posts stored in this meta field)
    * `$post_type` _(optional)_: _string_ (post type to only retrieve related posts of that post type)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related post (or _null_) is returned, otherwise an array of related posts (or empty array) will be returned)
* **Return Value:** _WP_Post|array|null_ (either a `WP_Post` (if `$single` is _true_) or an array of _WP_Post_ objects)

This function allows you to retrieve related posts of a specific post. Related posts are any posts which are specified in the registered meta fields of that post. To register a field like that, it must use the special key 'posts' in the field's 'options' array. The parameters `$meta_key` and `$post_type` allow to only return specific related posts (useful if there are different types of relations, separated by meta key).

## `wpptd_get_post_related_terms( $id, $meta_key = '', $taxonomy = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (post ID to retrieve the related terms for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related terms stored in this meta field)
    * `$taxonomy` _(optional)_: _string_ (taxonomy to only retrieve related terms of that taxonomy)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related term (or _null_) is returned, otherwise an array of related terms (or empty array) will be returned)
* **Return Value:** _WP_Term|array|null_ (either a `WP_Term` (if `$single` is _true_) or an array of _WP_Term_ objects)

This function allows you to retrieve related terms of a specific post. Related terms are any terms which are specified in the registered meta fields of that post. To register a field like that, it must use the special key 'terms' in the field's 'options' array. The parameters `$meta_key` and `$taxonomy` allow to only return specific related terms (useful if there are different types of relations, separated by meta key). Note that a term defined in the post's taxonomies is not considered a related term here. Use the regular WordPress functions for that instead.

## `wpptd_get_post_related_users( $id, $meta_key = '', $role = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (post ID to retrieve the related users for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related users stored in this meta field)
    * `$role` _(optional)_: _string_ (role to only retrieve related users of that role)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related user (or _null_) is returned, otherwise an array of related users (or empty array) will be returned)
* **Return Value:** _WP_User|array|null_ (either a `WP_User` (if `$single` is _true_) or an array of _WP_User_ objects)

This function allows you to retrieve related users of a specific post. Related users are any users which are specified in the registered meta fields of that post. To register a field like that, it must use the special key 'users' in the field's 'options' array. The parameters `$meta_key` and `$role` allow to only return specific related users (useful if there are different types of relations, separated by meta key). Note that a the author of a post is not considered a related user here. Use the regular WordPress functions for that instead.

## `wpptd_get_term_related_posts( $id, $meta_key = '', $post_type = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve the related posts for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related posts stored in this meta field)
    * `$post_type` _(optional)_: _string_ (post type to only retrieve related posts of that post type)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related post (or _null_) is returned, otherwise an array of related posts (or empty array) will be returned)
* **Return Value:** _WP_Post|array|null_ (either a `WP_Post` (if `$single` is _true_) or an array of _WP_Post_ objects)

This function allows you to retrieve related posts of a specific term. Related posts are any posts which are specified in the registered meta fields of that term. To register a field like that, it must use the special key 'posts' in the field's 'options' array. The parameters `$meta_key` and `$post_type` allow to only return specific related posts (useful if there are different types of relations, separated by meta key). Note that a post of that term in a taxonomy is not considered a related post here. Use the regular WordPress functions for that instead.

## `wpptd_get_term_related_terms( $id, $meta_key = '', $taxonomy = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve the related terms for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related terms stored in this meta field)
    * `$taxonomy` _(optional)_: _string_ (taxonomy to only retrieve related terms of that taxonomy)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related term (or _null_) is returned, otherwise an array of related terms (or empty array) will be returned)
* **Return Value:** _WP_Term|array|null_ (either a `WP_Term` (if `$single` is _true_) or an array of _WP_Term_ objects)

This function allows you to retrieve related terms of a specific term. Related terms are any terms which are specified in the registered meta fields of that term. To register a field like that, it must use the special key 'terms' in the field's 'options' array. The parameters `$meta_key` and `$taxonomy` allow to only return specific related terms (useful if there are different types of relations, separated by meta key).

## `wpptd_get_term_related_users( $id, $meta_key = '', $role = '', $single = false )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve the related users for)
    * `$meta_key` _(optional)_: _string_ (meta key to only retrieve related users stored in this meta field)
    * `$role` _(optional)_: _string_ (role to only retrieve related users of that role)
    * `$single` _(optional)_: _boolean_ (if _true_, a single related user (or _null_) is returned, otherwise an array of related users (or empty array) will be returned)
* **Return Value:** _WP_User|array|null_ (either a `WP_User` (if `$single` is _true_) or an array of _WP_User_ objects)

This function allows you to retrieve related users of a specific term. Related users are any users which are specified in the registered meta fields of that term. To register a field like that, it must use the special key 'users' in the field's 'options' array. The parameters `$meta_key` and `$role` allow to only return specific related users (useful if there are different types of relations, separated by meta key).

## `wpptd_supports_termmeta()`

* **Return Value:** _boolean_ (_true_ if term meta is supported by this WordPress setup, otherwise false)

This function checks whether term meta is supported. This should return _true_ as long as you're at least using WordPress version 4.4.

## `wpptd_get_taxonomy( $id )`

* **Parameters:**
    * `$id` _(required)_: _integer_ (term ID to retrieve its taxonomy)
* **Return Value:** _string|false_ (name of the taxonomy of that term, or _false_ it the term does not exist)

This function is the term equivalent of the WordPress Core function `get_post_type( $id )`. It returns the taxonomy name for a term.