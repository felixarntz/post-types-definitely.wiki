* **Class:** [`WPPTD\Components\TermField`](https://github.com/felixarntz/post-types-definitely/blob/master/inc/WPPTD/Components/TermField.php)
* **Slug must be:** unique among all field instances within the same taxonomy
* **Possible parents:** `WPPTD\Components\TermMetabox`
* **Possible children:** none

This component represents a term meta field in the WordPress backend. It takes care of rendering the field as well as validating and storing the meta value. The slug of the field will, at the same time, be the meta key. In other words, if you want to retrieve a field's current value, you should call `wpptd_get_term_meta( $term_id, $field_slug )`.

## Properties

The properties of this class are fully similar to the ones in the general [Field Component](https://github.com/felixarntz/post-types-definitely/wiki/Field-Component).