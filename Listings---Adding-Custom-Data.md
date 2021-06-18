## Displaying new fields

There are 3 options for displaying fields.
```
do_action( 'lsx_bd_listing_form_start' ); // Before any of the forms fields.
do_action( 'lsx_bd_listing_form' ); // After the fields, but before the submit button.
do_action( 'lsx_bd_listing_form_end' ); // After the submit button.
```

You can output custom HTML for the field, or use the [woocommerce_form_field](http://hookr.io/functions/woocommerce_form_field/) function to match the styling of the rest of the fields.

### Example

```
add_action( 'lsx_bd_save_listing', 'output_fields' );

function output_fields() {
  ?>
    <fieldset class="custom-fieldset">
      <legend>My Data</legend>
      <?php // woocommerce_form_field(); ?>
    </fieldset>					
  <?php
}
```

## Saving your information

You will need to save the information that is posted through from the form. We will use the [lsx_bd_save_listing](https://github.com/lightspeeddevelopment/lsx-business-directory/blob/master/classes/integrations/woocommerce/class-form-handler.php#L252) action for that.

```
add_action( 'lsx_bd_save_listing', 'custom_data', 10, 2 );

function custom_data( $listing_id, $form_handler ) {
  // $value = sanitize_text_field( wp_unslash( $_POST['your_key'] ) );
  // Save your custom data here.
  // update_post_meta( $listing_id, 'your_key', $value, true );
}
```