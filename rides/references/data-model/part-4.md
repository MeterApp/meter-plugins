# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## QuoteResponseWrite

Preview or applied answer to a quote.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `status` | string (optional) |  | everyone | Saved-proposal outcome; absent on older servers. |
| `proposal` | object\|null (optional) |  | everyone | Saved proposal and expiry. Confirm its exact changes before applying; absent on older servers. |
| `proposal.id` | string |  | everyone | Opaque saved proposal id. |
| `proposal.notes` | array (optional) |  | everyone | Warnings and consequences to show alongside the exact changes before confirmation; absent on older servers or when there are no notes. |
| `proposal.notes[].code` | string |  | everyone | Stable warning or explanatory-note code. |
| `proposal.notes[].text` | string |  | everyone | Human-readable consequence or context to show with the proposed changes. |
| `proposal.status` | string |  | everyone | Current saved proposal state; unknown future states must be preserved. |
| `proposal.risk` | enum |  | everyone | Effective risk after field-level escalation. Values: `low`, `standard`, `sensitive`. |
| `proposal.expires_at` | string |  | everyone | Time after which this proposal can no longer be applied. |
| `proposal.applied_at` | string\|null (optional) |  | everyone | Time the proposal was applied, if it was applied. |
| `proposal.replayed` | boolean (optional) |  | everyone | True when returning a stored result without applying again. |
| `applied` | boolean |  | everyone | True when the change was written. False on a dry run or when nothing differed from the current values. |
| `dry_run` | boolean |  | everyone | True when the call was a preview: values were validated and authorized but nothing was written. |
| `changes` | array |  | everyone | Field-level changes (empty when every requested value already matched). Summarize these back to the human. |
| `changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `quote_response` | object |  | everyone | The rider's answer to a fleet's quote. |
| `quote_response.quote_id` | string |  | everyone | Quote id. |
| `quote_response.decision` | enum |  | everyone | The rider's answer. Values: `accept`, `decline`. |
| `quote_response.status` | string |  | everyone | Quote status: open before the answer, converted once accepted, declined once declined. |
| `quote_response.fleet_name` | string\|null |  | everyone | Who sent the quote. |
| `quote_response.pickup` | object |  | everyone | Pickup. |
| `quote_response.pickup.name` | string\|null |  | everyone | Place name, or null. |
| `quote_response.pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `quote_response.dropoff` | object\|null |  | everyone | Drop-off, or null. |
| `quote_response.dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `quote_response.dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `quote_response.pickup_time` | string\|null | ISO 8601 | everyone | Scheduled pickup (ISO 8601), or null for as soon as possible. |
| `quote_response.price` | object\|null |  | everyone | Quoted price, or null. |
| `quote_response.price.amount_minor` | number | minor currency units | everyone | Amount in minor units. |
| `quote_response.price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `quote_response.price.display` | string |  | everyone | Amount formatted for the human. |
| `quote_response.expires_at` | string | ISO 8601 | everyone | When the quote stops accepting answers. |
| `quote_response.payment` | enum |  | everyone | none_at_booking: accepting books the ride with nothing charged now. saved_card: the card saved in the rider's Meter account is held. meter_page: the human accepts and pays on Meter's quote page. Values: `none_at_booking`, `saved_card`, `meter_page`. |
| `quote_response.booking_id` | string\|null |  | everyone | Booking the accepted quote became; null otherwise. |
| `quote_response.next_step` | enum |  | everyone | confirm: a preview, ask the human then confirm with proposal_id. done: applied. open_link: Meter does not apply this in chat; send the human action_link and do not confirm. finish_payment: applied, but the bank needs the human; send action_link. Values: `confirm`, `done`, `open_link`, `finish_payment`. |
| `quote_response.action_link` | object\|null |  | everyone | Quote page (open_link) or booking page (done, finish_payment). |
| `quote_response.action_link.action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `quote_response.action_link.label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `quote_response.action_link.url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `quote_response.action_link.where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `quote_response.action_link.where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `quote_response.action_link.why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
## RideRatingWrite

Preview or saved ride rating.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `status` | string (optional) |  | everyone | Saved-proposal outcome; absent on older servers. |
| `proposal` | object\|null (optional) |  | everyone | Saved proposal and expiry. Confirm its exact changes before applying; absent on older servers. |
| `proposal.id` | string |  | everyone | Opaque saved proposal id. |
| `proposal.notes` | array (optional) |  | everyone | Warnings and consequences to show alongside the exact changes before confirmation; absent on older servers or when there are no notes. |
| `proposal.notes[].code` | string |  | everyone | Stable warning or explanatory-note code. |
| `proposal.notes[].text` | string |  | everyone | Human-readable consequence or context to show with the proposed changes. |
| `proposal.status` | string |  | everyone | Current saved proposal state; unknown future states must be preserved. |
| `proposal.risk` | enum |  | everyone | Effective risk after field-level escalation. Values: `low`, `standard`, `sensitive`. |
| `proposal.expires_at` | string |  | everyone | Time after which this proposal can no longer be applied. |
| `proposal.applied_at` | string\|null (optional) |  | everyone | Time the proposal was applied, if it was applied. |
| `proposal.replayed` | boolean (optional) |  | everyone | True when returning a stored result without applying again. |
| `applied` | boolean |  | everyone | True when the change was written. False on a dry run or when nothing differed from the current values. |
| `dry_run` | boolean |  | everyone | True when the call was a preview: values were validated and authorized but nothing was written. |
| `changes` | array |  | everyone | Field-level changes (empty when every requested value already matched). Summarize these back to the human. |
| `changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `ride_rating` | object |  | everyone | The rider's rating of one completed ride. |
| `ride_rating.booking_id` | string |  | everyone | Booking id. |
| `ride_rating.rating` | number |  | everyone | Stars, 1-5. |
| `ride_rating.tags` | array |  | everyone | Selected reasons. |
| `ride_rating.comment` | string\|null |  | everyone | Comment, or null. |
| `ride_rating.replaced_rating` | number\|null |  | everyone | The rider's earlier rating this one replaces, or null. |
| `ride_rating.tip_link` | object\|null |  | everyone | Meter page where the human can tip the driver; null when unavailable. |
| `ride_rating.tip_link.action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `ride_rating.tip_link.label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `ride_rating.tip_link.url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `ride_rating.tip_link.where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `ride_rating.tip_link.where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `ride_rating.tip_link.why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
## RideIssueReportWrite

Preview or filed ride issue report.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `status` | string (optional) |  | everyone | Saved-proposal outcome; absent on older servers. |
| `proposal` | object\|null (optional) |  | everyone | Saved proposal and expiry. Confirm its exact changes before applying; absent on older servers. |
| `proposal.id` | string |  | everyone | Opaque saved proposal id. |
| `proposal.notes` | array (optional) |  | everyone | Warnings and consequences to show alongside the exact changes before confirmation; absent on older servers or when there are no notes. |
| `proposal.notes[].code` | string |  | everyone | Stable warning or explanatory-note code. |
| `proposal.notes[].text` | string |  | everyone | Human-readable consequence or context to show with the proposed changes. |
| `proposal.status` | string |  | everyone | Current saved proposal state; unknown future states must be preserved. |
| `proposal.risk` | enum |  | everyone | Effective risk after field-level escalation. Values: `low`, `standard`, `sensitive`. |
| `proposal.expires_at` | string |  | everyone | Time after which this proposal can no longer be applied. |
| `proposal.applied_at` | string\|null (optional) |  | everyone | Time the proposal was applied, if it was applied. |
| `proposal.replayed` | boolean (optional) |  | everyone | True when returning a stored result without applying again. |
| `applied` | boolean |  | everyone | True when the change was written. False on a dry run or when nothing differed from the current values. |
| `dry_run` | boolean |  | everyone | True when the call was a preview: values were validated and authorized but nothing was written. |
| `changes` | array |  | everyone | Field-level changes (empty when every requested value already matched). Summarize these back to the human. |
| `changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `ride_issue_report` | object |  | everyone | An app, booking or payment problem reported to Meter. Never changes a rating. |
| `ride_issue_report.booking_id` | string |  | everyone | Booking id. |
| `ride_issue_report.category` | enum |  | everyone | Issue category. Values: `app_problem`, `notification_problem`, `booking_problem`, `dispatch_problem`, `wrong_fare_shown`, `payment_problem`, `trip_status_wrong`, `other`. |
| `ride_issue_report.description` | string |  | everyone | What went wrong. |
| `ride_issue_report.reference_number` | number\|null |  | everyone | Meter support reference once filed; null in a preview. |
## RatingPrompt

Which ride to rate, and the reasons a rating may carry.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `prompt` | object\|null |  | everyone | The newest completed ride waiting for a rating, or null. |
| `prompt.booking_id` | string |  | everyone | Booking to rate. |
| `prompt.completed_at` | string | ISO 8601 | everyone | When the ride ended. |
| `prompt.prompt_expires_at` | string | ISO 8601 | everyone | When Meter stops asking for this rating. |
| `prompt.driver_first_name` | string\|null |  | everyone | Driver first name. |
| `prompt.fleet_name` | string\|null |  | everyone | Fleet display name. |
| `compliment_tags` | array |  | everyone | Reasons rate_ride accepts with 4-5 stars. |
| `issue_tags` | array |  | everyone | Reasons rate_ride accepts with 1-3 stars. |
## BookingCancellationWrite

Preview or confirmed booking cancellation.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `status` | string (optional) |  | everyone | Saved-proposal outcome; absent on older servers. |
| `proposal` | object\|null (optional) |  | everyone | Saved proposal and expiry. Confirm its exact changes before applying; absent on older servers. |
| `proposal.id` | string |  | everyone | Opaque saved proposal id. |
| `proposal.notes` | array (optional) |  | everyone | Warnings and consequences to show alongside the exact changes before confirmation; absent on older servers or when there are no notes. |
| `proposal.notes[].code` | string |  | everyone | Stable warning or explanatory-note code. |
| `proposal.notes[].text` | string |  | everyone | Human-readable consequence or context to show with the proposed changes. |
| `proposal.status` | string |  | everyone | Current saved proposal state; unknown future states must be preserved. |
| `proposal.risk` | enum |  | everyone | Effective risk after field-level escalation. Values: `low`, `standard`, `sensitive`. |
| `proposal.expires_at` | string |  | everyone | Time after which this proposal can no longer be applied. |
| `proposal.applied_at` | string\|null (optional) |  | everyone | Time the proposal was applied, if it was applied. |
| `proposal.replayed` | boolean (optional) |  | everyone | True when returning a stored result without applying again. |
| `applied` | boolean |  | everyone | True when the change was written. False on a dry run or when nothing differed from the current values. |
| `dry_run` | boolean |  | everyone | True when the call was a preview: values were validated and authorized but nothing was written. |
| `changes` | array |  | everyone | Field-level changes (empty when every requested value already matched). Summarize these back to the human. |
| `changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `booking_action` | object |  | everyone | Minimal committed booking cancellation; never proof of provider money movement. |
| `booking_action.booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `booking_action.outcome` | enum |  | everyone | The booking cancellation committed; provider settlement is separate. Values: `cancellation_committed`. |
| `booking_action.settlement` | enum |  | everyone | Financial/provider settlement was queued, not confirmed. Read get_booking for current handoff state. Values: `pending`. |
| `booking_action.fee_unit_amount` | number |  | everyone | Approved cancellation fee in the explicit currency's minor units; not proof of a charge. |
| `booking_action.currency_code` | string |  | everyone | Supported currency of the approved fee. |
## Booking

A booking (scheduled ride). No payment-provider ids, internal snapshots or dispatch internals.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Opaque booking id (a scheduled ride). |
| `fleet_id` | string\|null |  | everyone | Fleet the ride was booked with, or null for a solo driver booking. |
| `status` | enum |  | everyone | Booking lifecycle: pending (awaiting a driver), confirmed (driver assigned), in_progress, completed, canceled, pending_payment (rider must pay before it is dispatched). Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `agent_action_status` | object (optional) |  | everyone | Details-only agent cancellation and reminder progress; omitted from list_bookings. |
| `agent_action_status.cancellation_settlement` | enum\|null |  | everyone | Native cancellation processor progress. Completed is not proof of a charge, refund or notification delivery; manual_handoff requires human review. Values: `pending`, `processing`, `completed`, `manual_handoff`. |
| `agent_action_status.payment_reminder_delivery` | enum\|null |  | everyone | Latest agent reminder delivery state; sending or unknown must not be automatically resent. Values: `pending`, `preparing`, `sending`, `completed`, `superseded`, `unknown`. |
| `agent_action_status.has_ambiguous_reminder` | boolean |  | everyone | A reminder may have been delivered; inspect before another reminder. |
| `is_asap` | boolean |  | everyone | True for on-demand ("as soon as possible") rides. |
| `is_time_booking` | boolean |  | everyone | True for hourly / by-the-hour bookings. |
| `booking_source` | string\|null |  | everyone | Where the booking came from: web, web_embedded, rider_app, meter_app, admin_web, voice, messaging. |
| `scheduled_at` | string | ISO 8601 | everyone | Requested pickup time. |
| `timezone` | string |  | everyone | IANA timezone of the pickup. |
| `pickup` | object |  | everyone | Pickup place. |
| `pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `dropoff` | object\|null |  | everyone | Drop-off place, or null for open-ended time bookings. |
| `dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `stop_count` | number |  | everyone | Number of intermediate stops. |
| `passenger_count` | number |  | everyone | Passengers requested. |
| `estimated_distance_meters` | number\|null | meters | everyone | Estimated route distance. |
| `estimated_duration_seconds` | number\|null | seconds | everyone | Estimated route duration. |
| `estimate` | object\|null |  | everyone | Upfront quote, or null when not priced. |
| `estimate.currency` | string |  | everyone | Currency of total_minor. |
| `estimate.total_minor` | number | minor currency units | everyone | Quoted total shown to the rider, in minor units. |
| `ride_option` | object\|null |  | everyone | Vehicle class booked, or null. |
| `ride_option.id` | string |  | everyone | Ride option id. |
| `ride_option.name` | string |  | everyone | Ride option name. |
| `ride_option.type` | string |  | everyone | Ride option type. |
| `ride_option.capacity` | number |  | everyone | Passenger capacity. |
| `assigned_driver` | object\|null |  | everyone | Driver assigned to the ride, or null while pending. |
| `assigned_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `assigned_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `preferred_driver` | object\|null |  | everyone | Driver the rider or dispatcher preferred, or null. |
| `preferred_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `preferred_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `rider` | object\|null |  | everyone | The rider, or null for a driver-entered booking without a rider. |
| `rider.display_name` | string\|null |  | everyone | Rider display name, or null. |
| `rider.phone` | string\|null |  | owner, admin, driver, rider | Rider phone (E.164). Only for fleet owners/admins, the assigned driver, or the rider themselves; null otherwise. |
| `rider.email` | string\|null |  | owner, admin, rider | Rider email. Only for fleet owners/admins or the rider themselves; null otherwise. |
| `notes` | string\|null |  | everyone | Pickup instructions the rider or dispatcher wrote for the driver. |
| `flight_number` | string\|null |  | everyone | Flight number for airport pickups, or null. |
| `cancellation_reason` | string\|null |  | everyone | Stored cancellation reason enum, or null. |
| `pre_payment_status` | string |  | everyone | Payment authorization state (stored enum). |
| `trip_id` | string\|null |  | everyone | Linked metered trip once the ride is completed, or null. |
| `created_at` | string | ISO 8601 | everyone | When the booking was created. |
| `updated_at` | string | ISO 8601 | everyone | When the booking last changed. |
## BookingPage

Result of list_bookings. Cursor pagination is by scheduled time.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].booking_id` | string |  | everyone | Opaque booking id (a scheduled ride). |
| `items[].fleet_id` | string\|null |  | everyone | Fleet the ride was booked with, or null for a solo driver booking. |
| `items[].status` | enum |  | everyone | Booking lifecycle: pending (awaiting a driver), confirmed (driver assigned), in_progress, completed, canceled, pending_payment (rider must pay before it is dispatched). Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `items[].agent_action_status` | object (optional) |  | everyone | Details-only agent cancellation and reminder progress; omitted from list_bookings. |
| `items[].agent_action_status.cancellation_settlement` | enum\|null |  | everyone | Native cancellation processor progress. Completed is not proof of a charge, refund or notification delivery; manual_handoff requires human review. Values: `pending`, `processing`, `completed`, `manual_handoff`. |
| `items[].agent_action_status.payment_reminder_delivery` | enum\|null |  | everyone | Latest agent reminder delivery state; sending or unknown must not be automatically resent. Values: `pending`, `preparing`, `sending`, `completed`, `superseded`, `unknown`. |
| `items[].agent_action_status.has_ambiguous_reminder` | boolean |  | everyone | A reminder may have been delivered; inspect before another reminder. |
| `items[].is_asap` | boolean |  | everyone | True for on-demand ("as soon as possible") rides. |
| `items[].is_time_booking` | boolean |  | everyone | True for hourly / by-the-hour bookings. |
| `items[].booking_source` | string\|null |  | everyone | Where the booking came from: web, web_embedded, rider_app, meter_app, admin_web, voice, messaging. |
| `items[].scheduled_at` | string | ISO 8601 | everyone | Requested pickup time. |
| `items[].timezone` | string |  | everyone | IANA timezone of the pickup. |
| `items[].pickup` | object |  | everyone | Pickup place. |
| `items[].pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].dropoff` | object\|null |  | everyone | Drop-off place, or null for open-ended time bookings. |
| `items[].dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].stop_count` | number |  | everyone | Number of intermediate stops. |
| `items[].passenger_count` | number |  | everyone | Passengers requested. |
| `items[].estimated_distance_meters` | number\|null | meters | everyone | Estimated route distance. |
| `items[].estimated_duration_seconds` | number\|null | seconds | everyone | Estimated route duration. |
| `items[].estimate` | object\|null |  | everyone | Upfront quote, or null when not priced. |
| `items[].estimate.currency` | string |  | everyone | Currency of total_minor. |
| `items[].estimate.total_minor` | number | minor currency units | everyone | Quoted total shown to the rider, in minor units. |
| `items[].ride_option` | object\|null |  | everyone | Vehicle class booked, or null. |
| `items[].ride_option.id` | string |  | everyone | Ride option id. |
| `items[].ride_option.name` | string |  | everyone | Ride option name. |
| `items[].ride_option.type` | string |  | everyone | Ride option type. |
| `items[].ride_option.capacity` | number |  | everyone | Passenger capacity. |
| `items[].assigned_driver` | object\|null |  | everyone | Driver assigned to the ride, or null while pending. |
| `items[].assigned_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `items[].assigned_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `items[].preferred_driver` | object\|null |  | everyone | Driver the rider or dispatcher preferred, or null. |
| `items[].preferred_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `items[].preferred_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `items[].rider` | object\|null |  | everyone | The rider, or null for a driver-entered booking without a rider. |
| `items[].rider.display_name` | string\|null |  | everyone | Rider display name, or null. |
| `items[].rider.phone` | string\|null |  | owner, admin, driver, rider | Rider phone (E.164). Only for fleet owners/admins, the assigned driver, or the rider themselves; null otherwise. |
| `items[].rider.email` | string\|null |  | owner, admin, rider | Rider email. Only for fleet owners/admins or the rider themselves; null otherwise. |
| `items[].notes` | string\|null |  | everyone | Pickup instructions the rider or dispatcher wrote for the driver. |
| `items[].flight_number` | string\|null |  | everyone | Flight number for airport pickups, or null. |
| `items[].cancellation_reason` | string\|null |  | everyone | Stored cancellation reason enum, or null. |
| `items[].pre_payment_status` | string |  | everyone | Payment authorization state (stored enum). |
| `items[].trip_id` | string\|null |  | everyone | Linked metered trip once the ride is completed, or null. |
| `items[].created_at` | string | ISO 8601 | everyone | When the booking was created. |
| `items[].updated_at` | string | ISO 8601 | everyone | When the booking last changed. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## BookingAuditLog

Result of get_booking_audit_log.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | The booking these entries belong to. |
| `entries` | array |  | everyone | Timeline entries, newest first. |
| `entries[].at` | string | ISO 8601 | everyone | When the event happened. |
| `entries[].event` | string |  | everyone | Short event title, e.g. "Driver assigned". |
| `entries[].summary` | string\|null |  | everyone | One-line human summary, or null. |
| `entries[].actor_role` | enum |  | everyone | Role of whoever acted: owner, admin, driver, fleet_member (fleet user of unrecorded role), rider, system (automation), unknown. Never an id or name. Values: `owner`, `admin`, `driver`, `fleet_member`, `rider`, `system`, `unknown`. |
| `entries[].category` | string |  | everyone | Event category: booking_change, status, dispatch, notification, payment, route, rider, driver, system. |
| `entries[].outcome` | string |  | everyone | ok, invalid (rejected request), error, pending or unknown. |
| `entries[].field_changes` | array |  | everyone | Redacted field-level changes, possibly empty. |
| `entries[].field_changes[].field` | string |  | everyone | Machine name of the changed field (e.g. "scheduled_time"). |
| `entries[].field_changes[].label` | string |  | everyone | Human label of the changed field. |
| `entries[].field_changes[].old` | string\|null |  | everyone | Previous value as display text, or null. |
| `entries[].field_changes[].new` | string\|null |  | everyone | New value as display text, or null. |
| `next_cursor` | string\|null |  | everyone | Cursor for the next (older) page, or null. |
| `has_more` | boolean |  | everyone | True when older entries exist. |
