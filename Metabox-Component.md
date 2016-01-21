* **Class:** [`WPPTD\Components\Metabox`](https://github.com/felixarntz/post-types-definitely/blob/master/inc/WPPTD/Components/Metabox.php)
* **Slug must be:** unique among all metabox instances within the same post type
* **Possible parents:** `WPPTD\Components\PostType`
* **Possible children:** `WPPTD\Components\Field`

This component represents a metabox in a post editing screen of a specific post type. A metabox can group meta fields together and is draggable and toggable.

Note that, while there is an additional class `WPPTD\Components\TermMetabox`, it works exactly like this default metabox class, in fact it is a subclass of it. The reason it exists is the need for some adjustments when using term meta instead of post meta.

## Properties

### `title`

* **Type:** _string_
* **Default:** 'Metabox title'
* _(required)_

This defines the heading which will be displayed at the top of the metabox.

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This description will be shown right below the metabox title.

### `context`

* **Type:** _string_
* **Default:** 'advanced'
* _(optional)_

This property works like the `$context` parameter in the `add_meta_box()` function. It must be set to either 'normal', 'advanced' or 'side'.

### `priority`

* **Type:** _string_
* **Default:** 'default'
* _(optional)_

This property works like the `$priority` parameter in the `add_meta_box()` function. It must be set to either 'high', 'core', 'default' or 'low'.

### `callback`

* **Type:** _callable_
* **Default:** _false_
* _(optional)_

This can be a function which is called if the metabox does not contain any fields. You can use it to create metaboxes with custom content.  Note that this callback is not executed if there are fields in the metabox. However, if you don't include any fields, this property is required.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the metabox among the post type metaboxes with the same context and priority. Components with lower positions are displayed before components with higher positions.