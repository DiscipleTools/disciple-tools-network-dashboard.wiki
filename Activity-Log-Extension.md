## Extend the Activity Log and Track More Events

The activity log has a default set of activities that it tracks, but the activity log has been designed to be extended in a number of was so that groups could identify and track their own movement activities. There are 5 filters/actions that are required to do this. 

You can find a model inside the plugin code here: 

[/logging/log-generations.php](https://github.com/DiscipleTools/disciple-tools-network-dashboard/blob/master/logging/log-generations.php)

and a more advanced version here:

[/logging/log-new-posts.php](https://github.com/DiscipleTools/disciple-tools-network-dashboard/blob/master/logging/log-new-posts.php)


***

## Basic Actions and Filters Needed


## Registering actions to be tracked

```
/**
 * REGISTER ACTION
 */
add_filter( 'dt_network_dashboard_register_actions', function($actions){

    $actions['new_action'] = array(
        'key' => 'new_action',
        'label' => 'Label For New Action',
        'message_pattern' => array()
    );
    return $action
}
, 10, 1 );
```

Replace the new_action with your unique key and "Label for New Action" with your readable name of the action.


***

Catch action in the system and turn them into a movement log entry. Here are two examples, one for a newly created post and one for an updated post.

```
/**
 * CREATE LOG
 */
add_action( 'dt_post_created', function( $post_type, $post_id, $initial_fields ) {

    /* new_contact */
    if ( $post_type === 'contacts' ) {

        $location = DT_Network_Activity_Log::get_location_details( $post_id );
        $data = array(
            array(
                'site_id' => dt_network_site_id(),
                'site_object_id' => $post_id,
                'action' => 'new_contact',
                'category' => '',
                'location_type' => $location['location_type'], // id, grid, lnglat, no_location
                'location_value' => $location['location_value'],
                'payload' => array(
                    'language' => get_locale(),
                ),
                'timestamp' => time()
            )
        );

        DT_Network_Activity_Log::insert_log( $data );
    }

}, 10, 3 );

add_action( 'dt_post_updated', function( $post_type, $post_id, $initial_fields, $existing_post, $post ) {

    /* check if contact was created through the baptized_by contact create widget */
    if ( $post_type === 'contacts' && isset( $initial_fields['baptized_by'] ) ) {

        $location = DT_Network_Activity_Log::get_location_details( $post_id );
        $data = array(
            array(
                'site_id' => dt_network_site_id(),
                'site_object_id' => $post_id,
                'action' => 'new_baptism',
                'category' => '',
                'location_type' => $location['location_type'], // id, grid, lnglat, no_location
                'location_value' => $location['location_value'],
                'payload' => array(
                    'language' => get_locale(),
                ),
                'timestamp' => time()
            )
        );

        DT_Network_Activity_Log::insert_log( $data );
    }

}, 10, 5 );
```
`dt_network_dashboard_register_actions`
 This action registers the action keys that are to be used throughout the system. This is required.

`dt_post_created & dt_post_updated`
The post_created & post_updated actions fire after a post is created or updated and the action must be filtered to match the intended event. Once the event is identified, the location details can be collected, the data array constructed, and the log inserted.

`dt_network_dashboard_build_message`
This action interprets the key into the message to be displayed. This can be expanded to construct the message.

`dt_network_dashboard_rebuild_activity`
This action support the administrative area when the process to rebuild/resync the local database is triggered. Not all events might be able to be recreated, but nearly all that leave an activity log record in the standard  log system.
