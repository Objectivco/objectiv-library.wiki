It's super easy to get up and running with the Objectiv Library.

`$objectiv = new Objectiv\Objectiv;`

## Custom Post Types
It's super easy to register a new custom post type.

`$book = new Objectiv\PostType( 'book' );`

If you want to pass some custom args to the post type you can pass an array with the specific arguments that you want to customize.

`$book = new Objectiv\PostType( 'book', array( 'menu_icon' => 'dashicons-book' ) );`

## Custom Taxonomies

`$book_type = new Objectiv\Taxonomy( 'type', 'book' );`

To pass optional arguments pass in an array as the final parameter.

`$book_type = new Objectiv\Taxonomy( 'type', 'book', array( 'hierarchical' => false ) );`

