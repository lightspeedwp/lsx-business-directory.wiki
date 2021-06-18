Adding a new field to the listing is quite simple, there is 1 filter you need to use to add it in. This array is used to display the field and for saving the data.

Here you can see the array of fields.
```
add_action( 'lsx_bd_listing_fields', 'add_new_field', 10, 1 );
function add_new_field( $fields ) {
  $fields['social-media-accounts']['fields']['lsx_bd_tiktok'] = array(
    'type'     => 'text',
    'label'    => __( 'Tiktok', 'lsx-business-directory' ),
    'class'    => array( 'listing-tiktok form-row-last' ),
    'required' => false,
  );
  return $fields;
}
```

You can see the full array of fields here - 
[https://github.com/lightspeeddevelopment/lsx-business-directory/blob/master/includes/getters.php#L374-L606](https://github.com/lightspeeddevelopment/lsx-business-directory/blob/master/includes/getters.php#L374-L606)