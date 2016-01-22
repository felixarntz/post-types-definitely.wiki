Although you need to be able to write some PHP code to use _Post Types Definitely_, setting up post types with taxonomies, metaboxes and fields should be quite straightforward. All you need to know is:

* how to hook into a WordPress action
* how to call a single class function
* how to handle an array

Below you find an introduction on how to use _Post Types Definitely_. If you are interested in a general, deeper overview of how to use the _Definitely_ plugins, make sure to check out the [_WPDLib_ guide](https://github.com/felixarntz/wpdlib/wiki/Usage).

## Registering components

To register your own UI components using _Post Types Definitely_, you need to perform the following steps:

* write a new function that accepts a single parameter `$wpptd`
```php
function myplugin_register_post_types_and_taxonomies( $wpptd ) {
    
}
```
* hook the function into the `wpptd` action
```php
function myplugin_register_post_types_and_taxonomies( $wpptd ) {
    
}
add_action( 'wpptd', 'myplugin_register_post_types_and_taxonomies' );
```
* call the `add_components()` method of the `$wpptd` object, providing an array with all the nested components as the first parameter and a scope referring to your plugin/theme as the second parameter
```php
function myplugin_register_post_types_and_taxonomies( $wpptd ) {
    $wpptd->add_components( array(
        // components go in here
    ), 'myplugin' );
}
add_action( 'wpptd', 'myplugin_register_post_types_and_taxonomies' );
```

**Important:** Never place the code to register components into a function which is executed on a specific hook. The 'wpptd' action is run very early (on the 'after_setup_theme' action with a low priority) to ensure the data is available as soon as possible. By hooking it into 'after_setup_theme', it still allows both plugin and theme developers to use the hook.

## Components in _Post Types Definitely_

Each component consists of a slug (array key) and an array of properties (the array value to the slug). Every type of component has a different set of supported properties. You can find a detailed reference of all the components and their properties in the menu of this Wiki.

Components can be nested (i.e. a component can be a child of another component). There is a predefined component hierarchy though, so not every component can be a child or parent of any other. The component hierarchy of _Post Types Definitely_ is the following:

* Menu
    * PostType
        * Metabox
            * Field
        * Taxonomy
            * TermMetabox
                * TermField

This means that, for example, the components you put at the top level of your components array must always be components of type 'Menu'. To nest a component into another one, you have to include an additional array key in the parent's properties array which is a plural string that refers to the type of the component you're adding. For example, if you want to include one or more Metabox components in a PostType component, you need to add an array with the key 'metaboxes' in the post type's properties and put all the metaboxes inside it. But now, enough for the talking - examples probably show you more than the most eloquently written documentation can.

Since it sometimes makes sense to attach a taxonomy to multiple post types, you can do so in _Post Types Definitely_ as well: You only need to specify the array of taxonomy properties in one place and then, for all other post types where you need this taxonomy, simply specify the same taxonomy slug as key and as a value just a boolean _true_. This will result in the taxonomy object being only created once, but then added to all post types where you need it.

## Example

The following code will create a new admin menu for a custom post type 'event'. That post type contains a custom metabox with four fields, a text ('text') field, two date and time picker ('datetime') fields and a map picker ('map') field. The post type furthermore is connected to a custom taxonomy called 'event_type'. This taxonomy also contains a custom metabox, with one field which is a WordPress media picker ('media') field.

Note that this example also shows some of the enhancements of _Post Types Definitely_, for example adding/removing columns to the admin list table or adding a custom row action. You can find out more about these in the Post Type Component Reference and Taxonomy Component Reference respectively.

```php
function myplugin_add_event_post_type( $wpptd ) {
    $wpptd->add_components( array(
        // this is the menu for the post type
        'myplugin_event_menu'     => array(
            'label'                   => __( 'Events', 'myplugin' ),
            'icon'                    => plugin_dir_url( __FILE__ ) . '/assets/menu-icon.png',
            'position'                => 4.817,
            // all post types that should belong to that menu go into the following array
            'post_types'              => array(
                // this is the definition of the post type, accessible as a submenu item in the menu
                'event'                   => array(
                    'title'                   => __( 'Events', 'myplugin' ),
                    'singular_title'          => __( 'Event', 'myplugin' ),
                    'enter_title_here'        => __( 'Enter Event title', 'myplugin' ),
                    'public'                  => true,
                    'supports'                => array( 'title', 'editor', 'thumbnail' ),
                    'table_columns'           => array(
                        'date'                    => false,
                        'taxonomy-event_type'     => array(
                            'filterable'              => true,
                            'sortable'                => true,
                        ),
                        'meta-location'           => array(
                            'filterable'              => true,
                            'sortable'                => true,
                        ),
                        'meta-start_date'         => array(
                            'sortable'                => true,
                        ),
                    ),
                    'row_actions'             => array(
                        'notify_attendees'        => array(
                            'title'                   => __( 'Send Email to Attendees', 'myplugin' ),
                            'callback'                => 'myplugin_notify_attendees',
                        ),
                    ),
                    // all metaboxes that should belong to that post type go into the following array
                    'metaboxes'               => array(
                        // this is a metabox for that post type, accessible in the post editing screen
                        'event_information'       => array(
                            'title'                   => __( 'Event Information', 'myplugin' ),
                            'description'             => __( 'Here you can define general information about the event.', 'myplugin' ),
                            'context'                 => 'normal',
                            'priority'                => 'default',
                            // all fields that should belong to that metabox go into the following array
                            'fields'                  => array(
                                // this is a meta field in the metabox
                                'tagline'                 => array(
                                    'title'                   => __( 'Tagline', 'myplugin' ),
                                    'type'                    => 'text',
                                ),
                                // another meta field in the metabox
                                'start_date'              => array(
                                    'title'                   => __( 'Start Date', 'myplugin' ),
                                    'type'                    => 'datetime',
                                ),
                                // yet another meta field in the metabox
                                'end_date'                => array(
                                    'title'                   => __( 'End Date', 'myplugin' ),
                                    'type'                    => 'datetime',
                                ),
                                // one more field in the metabox
                                'location'                => array(
                                    'title'                   => __( 'Location', 'myplugin' ),
                                    'type'                    => 'map',
                                    'store'                   => 'address',
                                ),
                            ),
                        ),
                    ),
                    // all taxonomies that should belong to that post type go into the following array
                    'taxonomies'              => array(
                        // this is the definition of a taxonomy, available for the above post type
                        'event_type'              => array(
                            'title'                   => __( 'Event Types', 'myplugin' ),
                            'singular_title'          => __( 'Event Type', 'myplugin' ),
                            'public'                  => true,
                            'table_columns'           => array(
                                'meta-type_image'         => array(
                                    'title'                   => __( 'Image', 'myplugin' ),
                                ),
                            ),
                            'metaboxes'               => array(
                                // this is a metabox for that taxonomy, accessible in the term editing screen
                                'event_type_information'  => array(
                                    'title'                  => __( 'Event Type Information', 'myplugin' ),
                                    'description'            => __( 'Here you can define general information about the event type.', 'myplugin' ),
                                    'context'                => 'normal',
                                    'priority'               => 'high',
                                    // all fields that should belong to that metabox go into the following array
                                    'fields'                  => array(
                                        // this is a meta field in the metabox
                                        'type_image'              => array(
                                            'title'                   => __( 'Event Type Image', 'myplugin' ),
                                            'type'                    => 'media',
                                            'store'                   => 'url',
                                            'mime_types'              => 'image',
                                        ),
                                    ),
                                ),
                            ),
                        ),
                    ),
                ),
            ),
        ),
    ), 'myplugin' );
}
add_action( 'wpptd', 'myplugin_add_event_post_type' );
```

This should give you an understanding of how you can use _Post Types Definitely_ to create post types, taxonomies and related UI elements.

By the way, you can also add components to already existing components, simply by using the slug of an existing component. If you do so, your new nested components will be added to the original component as well. Moreover, WordPress Core elements are often detected automatically (even though WordPress Core obviously does not use components like _Post Types Definitely_ does). An example? In the above code, change the slug of the menu to a slug of a WordPress Core menu, for example 'posts'. No longer will your post type menu appear in a custom menu, but as a submenu in the WordPress Core 'Posts' menu. Note that you may remove the three menu properties 'label', 'icon' and 'position' now (since you only need those when actually setting up a new menu component).

## Retrieving meta values

All post meta values in _Post Types Definitely_ can be retrieved using the WordPress Core function `get_post_meta()`, like always, or you could use the two utility functions _Post Types Definitely_ provides. For example, let's say you used the above code in your plugin and you had a post of post type 'event' with ID 43 on your site. Then you could call `wpptd_get_post_meta_values( 43 )` to retrieve an array containing the keys 'tagline', 'start_date', 'end_date' and 'location', alongside with their current values. You can also access a specific meta value directly, for example you could call `wpptd_get_post_meta_value( 43, 'tagline' )` to only retrieve the value of the 'tagline' field. You find more details about these functions and why they're useful in the function reference of this Wiki.

The same applies for getting term meta values. While you can use the WordPress Core function `get_term_meta()`, using the _Post Types Definitely_ functions `wpptd_get_term_meta_values()` and `wpptd_get_term_meta_value()` respectively has some benefits over the core function. You find more details about these functions and why they're useful in the function reference of this Wiki.