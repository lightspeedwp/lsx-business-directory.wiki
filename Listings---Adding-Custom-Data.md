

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