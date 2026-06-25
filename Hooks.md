
## CMB2.php

- [`cmb2_after_form`](cmb2_after_form) Hook after form form has been rendered
- [`cmb2_before_form`](cmb2_before_form) Hook before form table begins
- [`cmb2_group_wrap_attributes`](cmb2_group_wrap_attributes) Allow for adding additional HTML attributes to a group wrapper.
- [`cmb2_wrap_classes`](cmb2_wrap_classes) Globally filter box wrap classes

## CMB2_Ajax.php

- [`oembed_ttl`](oembed_ttl)

## CMB2_Base.php

- [`deprecated_argument_run`](deprecated_argument_run) Fires when a deprecated argument is called. This is a WP core action.
- [`deprecated_argument_trigger_error`](deprecated_argument_trigger_error) Filters whether to trigger an error for deprecated arguments. This is a WP core filter.

## CMB2_Field.php

- [`cmb2_after_field_row`](cmb2_after_field_row) Hook after field row ends.
- [`cmb2_all_or_nothing_types`](cmb2_all_or_nothing_types)
- [`cmb2_before_field_row`](cmb2_before_field_row) Hook before field row begins.
- [`cmb2_default_filter`](cmb2_default_filter)
- [`cmb2_field_arguments`](cmb2_field_arguments) Filter the CMB2 Field arguments after processing.
- [`cmb2_field_arguments_raw`](cmb2_field_arguments_raw) Filtering the CMB2 Field arguments once merged with the defaults, but before further processing.
- [`cmb2_field_defaults`](cmb2_field_defaults) Filter the CMB2 Field defaults.
- [`cmb2_get_rest_value`](cmb2_get_rest_value) Filter the value before it is sent to the REST request.
- [`cmb2_non_repeatable_fields`](cmb2_non_repeatable_fields) Filter field types that are non-repeatable.
- [`cmb2_override_meta_remove`](cmb2_override_meta_remove) Filter whether to override removing of meta value.
- [`cmb2_override_meta_save`](cmb2_override_meta_save) Filter whether to override saving of meta value.
- [`cmb2_override_meta_value`](cmb2_override_meta_value) Filter whether to override getting of meta value.
- [`cmb2_repeat_table_row_types`](cmb2_repeat_table_row_types) By default, 'text_url' and 'text' fields get table-like styling
- [`cmb2_row_classes`](cmb2_row_classes) Globally filter row classes
- [`cmb2_save_field`](cmb2_save_field) Hooks after save field action.
- [`field_id`](field_id) Filter whether to override removing of meta value.

## CMB2_Hookup.php

- [`cmb2_can_save`](cmb2_can_save) Filter to determine if metabox is allowed to save.
- [`cmb2_enqueue_css`](cmb2_enqueue_css) Filter to determine if CMB2'S css should be enqueued.
- [`cmb2_enqueue_js`](cmb2_enqueue_js) Filter to determine if CMB2'S JS should be enqueued.
- [`cmb2_show_on`](cmb2_show_on) Filter to determine if metabox should show. Default is true.
- [`cmb2_style_dependencies`](cmb2_style_dependencies) Filters the registered style dependencies for the cmb2 stylesheet.

## CMB2_JS.php

- [`cmb2_footer_enqueue`](cmb2_footer_enqueue)
- [`cmb2_localized_data`](cmb2_localized_data)
- [`cmb2_script_dependencies`](cmb2_script_dependencies)

## CMB2_Options.php

- [`cmb2_no_override_option_get`](cmb2_no_override_option_get)
- [`cmb2_no_override_option_save`](cmb2_no_override_option_save)

## CMB2_Options_Hookup.php

- [`cmb2_tab_group_tabs`](cmb2_tab_group_tabs)

## CMB2_REST_Controller.php

- [`cmb2_rest_prepare`](cmb2_rest_prepare) Filter the prepared CMB2 item response.

## CMB2_REST_Controller_Boxes.php

- [`cmb2_api_get_boxes_permissions_check`](cmb2_api_get_boxes_permissions_check) By default, no special permissions needed.

## CMB2_Type_File_Base.php

- [`cmb2_valid_img_types`](cmb2_valid_img_types) Which image types are considered valid image file extensions.

## CMB2_Type_Taxonomy_Radio.php

- [`cmb2_taxonomy_radio_default_value`](cmb2_taxonomy_radio_default_value) Default (option-none) taxonomy-radio value.

## CMB2_Type_Taxonomy_Select.php

- [`cmb2_taxonomy_select_default_value`](cmb2_taxonomy_select_default_value) Default (option-none) taxonomy-select value.

## CMB2_Utils.php

- [`cmb2_meta_box_url`](cmb2_meta_box_url) Filter the CMB location url.

## GitLabApi.php

- [`puc_api_error`](puc_api_error)

## Metadata.php

- [`retain_fields`](retain_fields)

## PluginUpdateChecker.php

- [`request_info_result`](request_info_result)

## PucFactory.php

- [`puc_get_source_uri`](puc_get_source_uri)
- [`puc_get_vcs_service`](puc_get_vcs_service)

## Scheduler.php

- [`check_now`](check_now)
- [`first_check_time`](first_check_time)

## Ui.php

- [`manual_check_link`](manual_check_link)
- [`manual_check_message`](manual_check_message)
- [`view_details_link`](view_details_link)
- [`view_details_link_position`](view_details_link_position)

## UpdateChecker.php

- [`_options`](_options)
- [`_query_args`](_query_args)
- [`pre_inject_info`](pre_inject_info)
- [`pre_inject_update`](pre_inject_update)
- [`request_metadata_http_result`](request_metadata_http_result)
- [`request_update_result`](request_update_result)

## WP_REST_Controller.php

- [`rest_the_post`](rest_the_post) Filter the post.

## bootstrap.php

- [`cmb2_admin_init`](cmb2_admin_init) Fires on the admin side when CMB2 is included/loaded.
- [`cmb2_after_init`](cmb2_after_init) Fires after CMB2 initiation process has been completed
- [`cmb2_init`](cmb2_init) Fires when CMB2 is included/loaded
- [`cmb2_init_before_hookup`](cmb2_init_before_hookup) Fires after all CMB2 instances are created
- [`cmb2_meta_boxes`](cmb2_meta_boxes) For back-compat. Does the dirty-work of instantiating all the

## cmb-field-select2.php

- [`pw_cmb2_field_select2_asset_path`](pw_cmb2_field_select2_asset_path)

## helper-functions.php

- [`cmb2_get_metabox_form`](cmb2_get_metabox_form)
- [`cmb2_get_metabox_form_format`](cmb2_get_metabox_form_format)

## init.php

- [`plugin_locale`](plugin_locale)

## session-template.php

- [`wpcs_filter_single_session_speakers`](wpcs_filter_single_session_speakers)
- [`wpsc_single_taxonomies`](wpsc_single_taxonomies)

## wp-conference-schedule.php

- [`excerpt_more`](excerpt_more)
- [`wpcs_filter_session_speaker_meta_field`](wpcs_filter_session_speaker_meta_field) Filter session speaker meta field.
