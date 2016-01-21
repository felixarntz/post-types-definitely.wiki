* **Class:** [`WPPTD\Components\Taxonomy`](https://github.com/felixarntz/post-types-definitely/blob/master/inc/WPPTD/Components/Taxonomy.php)
* **Slug must be:** unique among all taxonomy instances
* **Possible parents:** `WPDLib\Components\PostType` (multiple post types allowed)
* **Possible children:** none

This component represents a taxonomy. You will usually use it to create and setup a custom taxonomy, but it can also represent one of the WordPress Core taxonomies if you specify the slug accordingly. In that case, you can use the component to alter various parts of that existing taxonomy.

## Properties

Note that many (but not all) properties work similar to the arguments in the WordPress Core function [`register_taxonomy()`](https://codex.wordpress.org/Function_Reference/register_taxonomy). There are some enhancements though, for example you may add help tabs to the taxonomy screens.

### `title`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This title should contain the plural name of the taxonomy. If you auto-generate the taxonomy labels, they will use this title. Note that if you don't specify a title, _Post Types Definitely_ will try to generate it from the taxonomy slug which is not what you want in most cases.

### `singular_title`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This should contain the singular name of the taxonomy. If you auto-generate the taxonomy labels, they will use this title. Note that if you don't specify a singular title, _Post Types Definitely_ will try to generate it from the taxonomy slug (or, if set, the title) which is not what you want in most cases.

### `title_gender`

* **Type:** _string_
* **Default: 'm'
* _(optional)_

This property only needs to be used if you would like to auto-generate the taxonomy labels (see below). Since many languages differentiate between the gender of a noun, setting this value appropriately will allow a more accurate auto-generation for the labels. It is recommended to always set it though, even if you specify all the labels manually. You can set the value to either 'm' (for masculine), 'f' (for feminine) or 'n' (for neuter).

### `labels`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property generally works like the `labels` argument of the `register_taxonomy()` function. However, there is a notable difference here: If a certain label is not specified, it will be generated automatically, using the `title` and `singular_title` properties respectively. This means that you can basically omit the whole property, but you will still have appropriate labels for everything. This is particularly useful if you are creating an English-only site for a client. However, if you're using a translated version of WordPress, there might be issues with the automated labels looking wrong because the grammatical nature of some languages is different / more complicated than in English, you should definitely be aware of that. So if you wanna be a 100% sure to have correct translations, you should provide all the labels manually - or, if you don't want to provide labels at all, you can also deactivate the auto-generation process by setting this property explicitly to `false`. The following is a list of supported labels with their auto-generated values for the 'category' post type:

* `name`: 'Categories'
* `singular_name`: 'Category'
* `menu_name`: 'Categories'
* `all_items`: 'All Categories'
* `add_new_item`: 'Add New Category'
* `edit_item`: 'Edit Category'
* `view_item`: 'View Category'
* `update_item`: 'Update Category'
* `new_item_name`: 'New Category Name'
* `search_items`: 'Search Categories'
* `popular_items`: 'Popular Categories'
* `not_found`: 'No Categories found'
* `separate_items_with_commas`: 'Separate Categories with commas'
* `add_or_remove_items`: 'Add or remove Categories'
* `choose_from_most_used`: 'Choose from the most used Categories'
* `parent_item`: 'Parent Category'
* `parent_item_colon`: 'Parent Category:'
* `items_list`: 'Categories list'
* `items_list_navigation`: 'Categories list navigation'
* `filter_by_item`: 'Filter by Category'

### `messages`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property is basically an enhancement of the `labels` property. It allows you to specify custom messages, shown for example when a temr of the taxonomy has been updated. Similar to the `labels` property, any message that you don't specify will be auto-generated. You can disable that behavior by setting the property explicitly to `false`. The following is a list of supported messages (they don't have slugs, but use numeric indices) with their auto-generated values for the 'category' taxonomy:

* `0`: _empty string_ (value not used)
* `1`: 'Category added.'
* `2`: 'Category deleted.'
* `3`: 'Category updated.'
* `4`: 'Category not added.'
* `5`: 'Category not updated.'
* `6`: 'Categories deleted.'

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This property works like the `description` argument of the `register_taxonomy()` function. If provided, the description will be shown in various locations throughout the WordPress backend.

### `public`

* **Type:** _boolean_
* **Default:** _true_
* _(optional)_

This property works like the `public` argument of the `register_taxonomy()` function. If you're creating a taxonomy that should be available to site visitors on the front end, this should be set to `true`.

### `show_ui`

* **Type:** _boolean_
* **Default:** _value of the `public` property_
* _(optional)_

This property works like the `show_ui` argument of the `register_taxonomy()` function.

### `show_in_menu`

* **Type:** _boolean_
* **Default:** _value of the `show_ui` property_
* _(optional)_

This property works like the `show_in_menu` argument of the `register_taxonomy()` function. The position of the taxonomy in the post type submenu is determined by its `position` property.

### `show_in_nav_menus`

* **Type:** _boolean_
* **Default:** _value of the `public` property_
* _(optional)_

This property works like the `show_in_nav_menus` argument of the `register_taxonomy()` function.

### `show_tagcloud`

* **Type:** _boolean_
* **Default:** _value of the `show_ui` property_
* _(optional)_

This property works like the `show_tagcloud` argument of the `register_taxonomy()` function.

### `show_in_quick_edit`

* **Type:** _boolean_
* **Default:** _value of the `show_ui` property_
* _(optional)_

This property works like the `show_in_quick_edit` argument of the `register_taxonomy()` function.

### `show_admin_column`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property works like the `show_admin_column` argument of the `register_taxonomy()` function. It is only used as a default though. A custom post type that is connected to the taxonomy may override this functionality.

### `capabilities`

* **Type:** _array_
* **Default:** _array( 'manage_terms' => 'manage_categories', 'edit_terms' => 'manage_categories', 'delete_terms' => 'manage_categories', 'assign_terms' => 'edit_posts' )_
* _(optional)_

This property works like the `capabilities` argument of the `register_taxonomy()` function.

### `hierarchical`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property works like the `hierarchical` argument of the `register_taxonomy()` function.

### `rewrite`

* **Type:** _boolean/array_
* **Default:** _null_
* _(optional)_

This property works like the `rewrite` argument of the `register_taxonomy()` function. However, if `null` is provided, _Post Types Definitely_ will set up this property automatically, depending on the `public` property:
* if the taxonomy is public, `rewrite` will be an array with the following key/value pairs:
    * `slug`: '{{taxonomy_slug}}' (the taxonomy's slug, with all underscores replaced with dashes)
    * `with_front`: _true_
    * `hierarchical`: _value of the `hierarchical` property_
    * `ep_mask`: _EP_NONE_ (WordPress constant)
* if the taxonomy is not public, `rewrite` will be set to _false_

### `query_var`

* **Type:** _boolean/string_
* **Default:** _true_
* _(optional)_

This property works like the `query_var` argument of the `register_taxonomy()` function.

### `sort`

* **Type:** _boolean_
* **Default:** _null_
* _(optional)_

This property works like the `sort` argument of the `register_taxonomy()` function.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the taxonomy's submenu item in its post type menu. Components with lower positions are displayed before components with higher positions.

### `table_columns`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

Using this array, you can alter the taxonomy's admin list table: You can remove core columns, add custom (sortable) columns for meta fields or something else and add filters for meta fields. Columns will appear in the order you specify them. Each item in the array must have a key and a value where the value is another array itself. Depending on what kind of content you would like to have in the table column, the key must have a certain format. The following formats are available:
* if you prefix a key with 'meta-', the column will display a meta field value
    * for example, if the key is 'meta-term_color', the column will display values for the meta key 'term_color'
    * the array can have the following fields:
        * `title`: a string to use as the column title _(optional)_
        * `sortable`: a boolean value whether this meta column should be sortable (this functionality will be build into the plugin when WordPress supports meta queries on terms) _(optional)_
        * `meta_key`: a string specifying the meta key; this field will be filled automatically depending on the array key, but you may specify it manually too _(optional)_
* if you prefix a key with 'custom-', the column will display some custom content
    * for example, if the key is 'custom-mytheme_print_column', you must define a function called `mytheme_print_column( $term_id )` which generates the column output for the term with ID `$term_id`
    * the array can have the following fields:
        * `title`: a string to use as the column title _(required)_
        * `custom_callback`: a function or method to be called; this field will be filled automatically depending on the array key, but you may specify it manually too; in fact, you have to specify it manually if the callback function can only be defined in array syntax _(optional)_
* if a key is set to either 'name', 'description', 'slug', 'links' or 'posts', it will refer to a WordPress Core column
    * this is only useful if you want to remove one of these columns; you can do so by specifying _false_ as the value (no array here!)

### `row_actions`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This array allows you to add custom row actions. A row action button will be displayed when you hover over a term's main column in the taxonomy list table. When you click it, the row action (it may be anything) is executed on that term.

* each array key must be the (unique) slug of a row action you would like to add, and its value must be an array with the following fields:
    * `title`: the title of the row action which is displayed to the user _(required)_
    * `callback`: the callback function which handles the action _(required)_; the callback function must accept a single parameter `$term_id` (a single term ID as _integer_) and it must either return a string containing some kind of success message or a `WP_Error` object containing some kind of error message

An example callback function could look like the following:
```php
function my_taxonomy_send_term_name_to_admin( $term_id ) {
    $admin_email = get_bloginfo( 'admin_email' );
    $subject = "A term name";
    $message = "Dear admin,\n\nthis is a term name on your website:\n\n";
    $message .= get_term( $term_id )->name . "\n";
    $message .= "\nRegards,\n\nYour WordPress Site\n";
    
    // note that, in the real world, you should make the strings translatable
    if ( wp_mail( $admin_email, $subject, $message ) ) {
        return 'The term name was sent to the admin successfully.';
    } else {
        return new WP_Error( 'term-name-not-sent', 'The term name could not be sent to the admin.' );
    }
}
```

### `bulk_actions`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This array allows you to add custom bulk actions. A bulk action is displayed as an option in the Bulk Action dropdown above/below the taxonomy list table. To execute a bulk action, you need to select one or more posts using the checkboxes before them, select the bulk action you would like to run and then hit 'Apply'. Bulk actions are pretty similar to row actions, except that a bulk action can affect multiple terms at the same time whereas a row action can only affect a single term.

* each array key must be the (unique) slug of a bulk action you would like to add, and its value must be an array with the following fields:
    * `title`: the title of the bulk action which is displayed in the dropdown _(required)_
    * `callback`: the callback function which handles the action _(required)_; the callback function must accept a single parameter `$term_ids` (array of _integer_ term IDs) and it must either return a string containing some kind of success message or a `WP_Error` object containing some kind of error message

An example callback function could look like the following (you might wanna compare it to the above example of a row action callback):
```php
function my_taxonomy_send_term_names_to_admin( $post_ids ) {
    $admin_email = get_bloginfo( 'admin_email' );
    $subject = "Some term names";
    $message = "Dear admin,\n\nthese are some term names on your website:\n\n";
    foreach ( $term_ids as $term_id ) {
        $message .= get_term( $term_id )->name . "\n";
    }
    $message .= "\nRegards,\n\nYour WordPress Site\n";
    
    // note that, in the real world, you should make the strings translatable and use the _n() function here
    if ( wp_mail( $admin_email, $subject, $message ) ) {
        return sprintf( '%s term names were sent to the admin successfully.', count( $term_ids ) );
    } else {
        return new WP_Error( 'term-names-not-sent', sprintf( '%s term names could not be sent to the admin.', count( $pterm_ids ) ) );
    }
}
```
A note to those who care about it: WordPress Core currently does not natively support custom bulk actions, so the implementation here is kind of hacky and, in terms of the UI, relies on a few lines of JavaScript. Just something to be aware of :)

### `help`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

With this array you can create help information to the term editing screen of this taxonomy (with tabs and optionally a sidebar, just like in WordPress Core). The array can contain the following keys:
* `tabs`: an array containing the help tabs' data, where, for each item, the key is the help tab's slug and the value are the help tab's properties as an array; each tab supports the following properties:
    * `title`: a string to use as the title for the help tab
    * `content`: a string containing the output for the help tab
    * `callback`: as an alternative to using `content`, this property can be used to specify a callback function to generate the output for the help tab
* `sidebar`: a string containing the output for the help sidebar (basic HTML is allowed)

### `list_help`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

This property works exactly like the `help` property (see above), the only significant difference is that the help tabs and sidebar defined here will not be added to the term editing screen of the taxonomy, but the term list overview screen of the taxonomy.