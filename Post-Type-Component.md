* **Class:** [`WPPTD\Components\PostType`](https://github.com/felixarntz/post-types-definitely/blob/master/inc/WPPTD/Components/PostType.php)
* **Slug must be:** unique among all post type instances
* **Possible parents:** `WPDLib\Components\Menu`
* **Possible children:** `WPPTD\Components\Metabox`, `WPPTD\Components\Taxonomy`

This component represents a post type. You will usually use it to create and setup a custom post type, but it can also represent one of the WordPress Core post types if you specify the slug accordingly. In that case, you can use the component to alter various parts of that existing post type.

## Properties

Note that many (but not all) properties work similar to the arguments in the WordPress Core function [`register_post_type()`](https://codex.wordpress.org/Function_Reference/register_post_type). There are some major enhancements though, for example you can completely adjust the post type's admin list table here (including sortable columns, filterable columns, row actions and bulk actions) or you may specify admin messages specific to the post type. You may also add help tabs to the post type screens.

### `title`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This title should contain the plural name of the post type. If you auto-generate the post type labels, they will use this title. Note that if you don't specify a title, _Post Types Definitely_ will try to generate it from the post type slug which is not what you want in most cases.

### `singular_title`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This should contain the singular name of the post type. If you auto-generate the post type labels, they will use this title. Note that if you don't specify a singular title, _Post Types Definitely_ will try to generate it from the post type slug (or, if set, the title) which is not what you want in most cases.

### `title_gender`

* **Type:** _string_
* **Default: 'm'
* _(optional)_

This property only needs to be used if you would like to auto-generate the post type labels (see below). Since many languages differentiate between the gender of a noun, setting this value appropriately will allow a more accurate auto-generation for the labels. It is recommended to always set it though, even if you specify all the labels manually. You can set the value to either 'm' (for masculine), 'f' (for feminine) or 'n' (for neuter).

### `labels`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property generally works like the `labels` argument of the `register_post_type()` function. However, there is a notable difference here: If a certain label is not specified, it will be generated automatically, using the `title` and `singular_title` properties respectively. This means that you can basically omit the whole property, but you will still have appropriate labels for everything. This is particularly useful if you are creating an English-only site for a client. However, if you're using a translated version of WordPress, there might be issues with the automated labels looking wrong because the grammatical nature of some languages is different / more complicated than in English, you should definitely be aware of that. So if you wanna be a 100% sure to have correct translations, you should provide all the labels manually - or, if you don't want to provide labels at all, you can also deactivate the auto-generation process by setting this property explicitly to `false`. The following is a list of supported labels with their auto-generated values for the 'post' post type:

* `name`: 'Posts'
* `singular_name`: 'Post'
* `menu_name`: 'Posts'
* `name_admin_bar`: 'Post'
* `all_items`: 'All Posts'
* `add_new`: 'Add New'
* `add_new_item`: 'Add New Post'
* `edit_item`: 'Edit Post'
* `new_item`: 'New Post'
* `view_item`: 'View Post'
* `search_items`: 'Search Posts'
* `not_found`: 'No Posts found'
* `not_found_in_trash`: 'No Posts found in Trash'
* `parent_item_colon`: 'Parent Post:'
* `featured_image`: 'Featured Post Image'
* `set_featured_image`: 'Set featured Post Image'
* `remove_featured_image`: 'Remove featured Post Image'
* `use_featured_image`: 'Use as featured Post Image'
* `items_list`: 'Posts list'
* `items_list_navigation`: 'Posts list navigation'
* `filter_items_list`: 'Filter Posts list'
* `insert_into_item`: 'Insert into Post content'
* `uploaded_to_this_item`: 'Uploaded to this Post'

### `messages`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property is basically an enhancement of the `labels` property. It allows you to specify custom messages, shown for example when a post of the post type has been updated. Similar to the `labels` property, any message that you don't specify will be auto-generated. You can disable that behavior by setting the property explicitly to `false`. Note that some messages need to contain several placeholders so that they can be used with the `sprintf()` syntax. The following is a list of supported messages (they don't have slugs, but use numeric indices) with their auto-generated values for the 'post' post type:

* `0`: _empty string_ (value not used)
* `1`: 'Post updated. &lt;a href="%s"&gt;View Post&lt;/a&gt;'
* `2`: 'Custom field updated.'
* `3`: 'Custom field deleted.'
* `4`: 'Post updated.'
* `5`: 'Post restored to revision from %s'
* `6`: 'Post published. &lt;a href="%s"&gt;View Post&lt;/a&gt;'
* `7`: 'Post saved.'
* `8`: 'Post submitted. &lt;a target="_blank" href="%s"&gt;Preview Post&lt;/a&gt;'
* `9`: 'Post scheduled for: &lt;strong&gt;%1$s&lt;/strong&gt;. &lt;a target="_blank" href="%2$s"&gt;Preview Post&lt;/a&gt;'
* `10`: 'Post draft updated. &lt;a target="_blank" href="%s"&gt;Preview Post&lt;/a&gt;'

### `bulk_messages`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property is basically an enhancement of the `labels` property. It allows you to specify custom messages which are shown after running a bulk action in the post list table screen. Similar to the `labels` property, any bulk message that you don't specify will be auto-generated. You can disable that behavior by setting the property explicitly to `false`. This property works a little different than the `messages` property since each bulk message has two versions: one is shown when only a single post is affected by the bulk action, the other is shown when multiple posts are affected at the same time. Note that all bulk messages need to contain a placeholder in `sprintf()` syntax which will be replaced by the number of posts affected. The following is a list of supported messages (each slug must have an array as value where the first item is the singular bulk message and the second item is the plural bulk message) with their auto-generated values for the 'post' post type:

* `updated`:
    * '%s Post updated.'
    * '%s Posts updated.'
* `locked`:
    * '%s Post not updated, somebody is editing it.'
    * '%s Posts not updated, somebody is editing them.'
* `deleted`:
    * '%s Post permanently deleted.'
    * '%s Posts permanently deleted.'
* `trashed`
    * '%s Post moved to the Trash.'
    * '%s Posts moved to the Trash.'
* `untrashed`
    * '%s Post restored from the Trash.'
    * '%s Posts restored from the Trash.'

### `enter_title_here`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This property allows to override the default 'Enter title here' placeholder which can be seen in the post editing screen if no title has been provided yet.

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This property works like the `description` argument of the `register_post_type()` function. If provided, the description will be shown in various locations throughout the WordPress backend.

### `public`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property works like the `public` argument of the `register_post_type()` function. If you're creating a post type that should be available to site visitors on the front end, you should set this to `true`.

### `exclude_from_search`

* **Type:** _boolean_
* **Default:** _opposite value of the `public` property_
* _(optional)_

This property works like the `exclude_from_search` argument of the `register_post_type()` function.

### `publicly_queryable`

* **Type:** _boolean_
* **Default:** _value of the `public` property_
* _(optional)_

This property works like the `publicly_queryable` argument of the `register_post_type()` function.

### `show_ui`

* **Type:** _boolean_
* **Default:** _value of the `public` property_
* _(optional)_

This property works like the `show_ui` argument of the `register_post_type()` function.

### `show_in_menu`

* **Type:** _boolean_
* **Default:** _value of the `show_ui` property_
* _(optional)_

This property works like the `show_in_menu` argument of the `register_post_type()` function. However, note that menus are created differently. The post type overview screen will be added to the parent menu component with the priority provided in the post type's `position` property. In other words, if the post type has the lowest `position` value among all the children of the parent menu, it will be the main menu item. Otherwise it will be added as a submenu item. This allows you to easily combine post types with other admin pages into one menu. You should not specify `menu_position` and `menu_icon` properties here since those will be taken from the parent menu.

### `show_add_new_in_menu`

* **Type:** _boolean_
* **Default:** _true_
* _(optional)_

In WordPress Core, each post type menu contains an 'Add New' submenu item. By setting this property to `false`, you can disable that behavior. It also works if the main post type page is added as a submenu item. This property has no effect if `show_in_menu` is set to false.

### `show_in_admin_bar`

* **Type:** _boolean_
* **Default:** _value of the `show_in_menu` property_
* _(optional)_

This property works like the `show_in_admin_bar` argument of the `register_post_type()` function.

### `show_in_nav_menus`

* **Type:** _boolean_
* **Default:** _value of the `public` property_
* _(optional)_

This property works like the `show_in_nav_menus` argument of the `register_post_type()` function.

### `capability_type`

* **Type:** _string/array_
* **Default:** 'post'
* _(optional)_

This property works like the `capability_type` argument of the `register_post_type()` function.

### `capabilities`

* **Type:** _array_
* **Default:** _array constructed by the `capability_type` property_
* _(optional)_

This property works like the `capabilities` argument of the `register_post_type()` function.

### `map_meta_cap`

* **Type:** _boolean_
* **Default:** _null_
* _(optional)_

This property works like the `map_meta_cap` argument of the `register_post_type()` function.

### `hierarchical`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property works like the `hierarchical` argument of the `register_post_type()` function.

### `supports`

* **Type:** _array_
* **Default:** _array( 'title', 'editor' )_
* _(optional)_

This property works like the `supports` argument of the `register_post_type()` function.

### `has_archive`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property works like the `has_archive` argument of the `register_post_type()` function.

### `rewrite`

* **Type:** _boolean/array_
* **Default:** _null_
* _(optional)_

This property works like the `rewrite` argument of the `register_post_type()` function. However, if `null` is provided, _Post Types Definitely_ will set up this property automatically, depending on the `public` property:
* if the post type is public, `rewrite` will be an array with the following key/value pairs:
    * `slug`: '{{post_type_slug}}' (the post type's slug, with all underscores replaced with dashes)
    * `with_front`: _false_
    * `ep_mask`: _EP_PERMALINK_ (WordPress constant)
* if the post type is not public, `rewrite` will be set to _false_

### `query_var`

* **Type:** _boolean/string_
* **Default:** _true_
* _(optional)_

This property works like the `query_var` argument of the `register_post_type()` function.

### `can_export`

* **Type:** _boolean_
* **Default:** _true_
* _(optional)_

This property works like the `can_export` argument of the `register_post_type()` function.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the post type's submenu item in the parent admin menu. Components with lower positions are displayed before components with higher positions.

### `table_columns`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

Using this array, you can alter the post type's admin list table: You can remove core columns, add custom (sortable) columns for taxonomies, meta fields or something else and add filters for taxonomies or meta fields. Columns will appear in the order you specify them. Each item in the array must have a key and a value where the value is another array itself. Depending on what kind of content you would like to have in the table column, the key must have a certain format. The following formats are available:
* if you prefix a key with 'meta-', the column will display a meta field value
    * for example, if the key is 'meta-post_relation', the column will display values for the meta key 'post_relation'
    * the array can have the following fields:
        * `title`: a string to use as the column title _(optional)_
        * `filterable`: a boolean value whether to add a filter dropdown for the meta column to the top of the screen _(optional)_
        * `sortable`: a boolean value whether this meta column should be sortable _(optional)_
        * `meta_key`: a string specifying the meta key; this field will be filled automatically depending on the array key, but you may specify it manually too _(optional)_
* if you prefix a key with 'taxonomy-', the column will display terms of a taxonomy
    * for example, if the key is 'taxonomy-category', the column will display terms for the taxonomy 'category'
    * the array can have the following fields:
        * `filterable`: a boolean value whether to add a filter dropdown for the taxonomy column to the top of the screen _(optional)_
        * `sortable`: a boolean value whether this taxonomy column should be sortable _(optional)_
        * `taxonomy_slug`: a string specifying the taxonomy slug; this field will be filled automatically depending on the array key, but you may specify it manually too _(optional)_
* if you prefix a key with 'custom-', the column will display some custom content
    * for example, if the key is 'custom-mytheme_print_column', you must define a function called `mytheme_print_column( $post_id )` which generates the column output for the post with ID `$post_id`
    * the array can have the following fields:
        * `title`: a string to use as the column title _(required)_
        * `custom_callback`: a function or method to be called; this field will be filled automatically depending on the array key, but you may specify it manually too; in fact, you have to specify it manually if the callback function can only be defined in array syntax _(optional)_
* if a key is set to either 'title', 'author', 'comments' or 'date', will refer to a WordPress Core column
    * this is only useful if you want to remove one of these columns; you can do so by specifying _false_ as the value (no array here!)

### `row_actions`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This array allows you to add custom row actions. A row action button will be displayed when you hover over a post's main column in the post type list table. When you click it, the row action (it may be anything) is executed on that post.

* each array key must be the (unique) slug of a row action you would like to add, and its value must be an array with the following fields:
    * `title`: the title of the row action which is displayed to the user _(required)_
    * `callback`: the callback function which handles the action _(required)_; the callback function must accept a single parameter `$post_id` (a single post ID as _integer_) and it must either return a string containing some kind of success message or a `WP_Error` object containing some kind of error message

An example callback function could look like the following:
```php
function my_post_type_send_post_title_to_admin( $post_id ) {
    $admin_email = get_bloginfo( 'admin_email' );
    $subject = "A post title";
    $message = "Dear admin,\n\nthis is a post title on your website:\n\n";
    $message .= get_the_title( $post_id ) . "\n";
    $message .= "\nRegards,\n\nYour WordPress Site\n";
    
    // note that, in the real world, you should make the strings translatable
    if ( wp_mail( $admin_email, $subject, $message ) ) {
        return 'The post title was sent to the admin successfully.';
    } else {
        return new WP_Error( 'post-title-not-sent', 'The post title could not be sent to the admin.' );
    }
}
```

### `bulk_actions`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This array allows you to add custom bulk actions. A bulk action is displayed as an option in the Bulk Action dropdown above/below the post type list table. To execute a bulk action, you need to select one or more posts using the checkboxes before them, select the bulk action you would like to run and then hit 'Apply'. Bulk actions are pretty similar to row actions, except that a bulk action can affect multiple posts at the same time whereas a row action can only affect a single post.

* each array key must be the (unique) slug of a bulk action you would like to add, and its value must be an array with the following fields:
    * `title`: the title of the bulk action which is displayed in the dropdown _(required)_
    * `callback`: the callback function which handles the action _(required)_; the callback function must accept a single parameter `$post_ids` (array of _integer_ post IDs) and it must either return a string containing some kind of success message or a `WP_Error` object containing some kind of error message

An example callback function could look like the following (you might wanna compare it to the above example of a row action callback):
```php
function my_post_type_send_post_titles_to_admin( $post_ids ) {
    $admin_email = get_bloginfo( 'admin_email' );
    $subject = "Some post titles";
    $message = "Dear admin,\n\nthese are some post titles on your website:\n\n";
    foreach ( $post_ids as $post_id ) {
        $message .= get_the_title( $post_id ) . "\n";
    }
    $message .= "\nRegards,\n\nYour WordPress Site\n";
    
    // note that, in the real world, you should make the strings translatable and use the _n() function here
    if ( wp_mail( $admin_email, $subject, $message ) ) {
        return sprintf( '%s post titles were sent to the admin successfully.', count( $post_ids ) );
    } else {
        return new WP_Error( 'post-titles-not-sent', sprintf( '%s post titles could not be sent to the admin.', count( $post_ids ) ) );
    }
}
```
A note to those who care about it: WordPress Core currently does not natively support custom bulk actions, so the implementation here is kind of hacky and, in terms of the UI, relies on a few lines of JavaScript. Just something to be aware of :)

### `help`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

With this array you can create help information to the post editing screen of this post type (with tabs and optionally a sidebar, just like in WordPress Core). The array can contain the following keys:
* `tabs`: an array containing the help tabs' data, where, for each item, the key is the help tab's slug and the value are the help tab's properties as an array; each tab supports the following properties:
    * `title`: a string to use as the title for the help tab
    * `content`: a string containing the output for the help tab
    * `callback`: as an alternative to using `content`, this property can be used to specify a callback function to generate the output for the help tab
* `sidebar`: a string containing the output for the help sidebar (basic HTML is allowed)

### `list_help`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property works exactly like the `help` property (see above), the only significant difference is that the help tabs and sidebar defined here will not be added to the post editing screen of the post type, but the post list overview screen of the post type.