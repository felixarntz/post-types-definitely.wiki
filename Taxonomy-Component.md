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