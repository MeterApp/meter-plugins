# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## RiderFleetPage

Bookable fleets for a rider.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Fleets, saved fleets first, then by rating and distance. |
| `items[].fleet_id` | string |  | everyone | Fleet id for estimate_ride and request_ride. |
| `items[].slug` | string\|null |  | everyone | Public booking-page slug, or null. |
| `items[].name` | string\|null |  | everyone | Fleet display name. |
| `items[].city` | string\|null |  | everyone | City the fleet is based in, or null. |
| `items[].region` | string\|null |  | everyone | Region or state code, or null. |
| `items[].country` | string\|null |  | everyone | ISO 3166-1 alpha-2 country, or null. |
| `items[].currency` | string\|null |  | everyone | ISO 4217 currency the fleet prices in, or null. |
| `items[].rating` | object |  | everyone | Public rating summary. |
| `items[].rating.average` | number\|null |  | everyone | Average rider rating from 1 to 5, or null. |
| `items[].rating.review_count` | number |  | everyone | Number of reviews. |
| `items[].is_saved` | boolean |  | everyone | True when the rider already saved or booked this fleet; saved fleets come first. |
| `items[].payment_at_booking` | enum |  | everyone | saved_card: a card saved in the rider's Meter account is held when booking; pay_driver_after_trip: no card is needed to book. Values: `saved_card`, `pay_driver_after_trip`. |
| `items[].service_types` | array |  | everyone | Ride products offered: POINT_TO_POINT, METERED and/or TIME. |
| `items[].max_capacity` | number\|null |  | everyone | Largest passenger capacity among ride options, or null. |
| `items[].distance_meters` | number\|null | meters | everyone | Distance from the searched point when known, or null. |
| `items[].booking_url` | string\|null |  | everyone | Public booking page, or null when the fleet has no slug. |
| `next_cursor` | string\|null |  | everyone | Send back as cursor for the next page; null when done. |
| `has_more` | boolean |  | everyone | True when another page exists. |
| `scope` | enum |  | everyone | nearby: fleets serving the searched point plus saved fleets; global: every publicly listed fleet matching the query. Values: `nearby`, `global`. |
## PlaceSearch

Places matching a text search.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `places` | array |  | everyone | Best matches first. Confirm the right one with the human when more than one is plausible. |
| `places[].name` | string |  | everyone | Place name. |
| `places[].address` | string |  | everyone | Formatted address. |
| `places[].place_id` | string\|null |  | everyone | Google place id, or null. |
| `places[].latitude` | number |  | everyone | Latitude in degrees. |
| `places[].longitude` | number |  | everyone | Longitude in degrees. |
## RideEstimate

Prices for a ride. Books nothing and holds no money.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet being booked. |
| `fleet_name` | string\|null |  | everyone | Fleet display name. |
| `pickup` | object |  | everyone | Pickup. |
| `pickup.name` | string\|null |  | everyone | Place name, or null. |
| `pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `dropoff` | object\|null |  | everyone | Drop-off, or null for a metered ride without one. |
| `dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `stops` | array |  | everyone | Intermediate stops in order. |
| `stops[].name` | string\|null |  | everyone | Place name, or null. |
| `stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `pickup_time` | string\|null | ISO 8601 | everyone | Requested pickup time (ISO 8601 with offset), or null for as soon as possible. |
| `timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `distance_meters` | number\|null | meters | everyone | Estimated route distance. |
| `duration_seconds` | number\|null | seconds | everyone | Estimated route duration. |
| `options` | array |  | everyone | Priced ride options, cheapest first. |
| `options[].ride_option_id` | string |  | everyone | Send to request_ride as ride_option_id. |
| `options[].estimate_id` | string |  | everyone | Server estimate reference for this option. |
| `options[].name` | string |  | everyone | Ride option name, e.g. Sedan. |
| `options[].capacity` | number\|null |  | everyone | Maximum passengers, or null. |
| `options[].recommended` | boolean |  | everyone | True for the option best matching the passenger count. |
| `options[].price` | object |  | everyone | Quoted price. |
| `options[].price.amount_minor` | number | minor currency units | everyone | Price the rider is quoted, in minor units. |
| `options[].price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `options[].price.display` | string |  | everyone | Price formatted for the human in the request locale. |
| `options[].price.mode` | enum |  | everyone | fixed: the quoted price is the fare; estimate: the final fare can change (for example overtime); metered: charged by the meter, the amount is an estimate. Values: `fixed`, `estimate`, `metered`. |
| `options[].price.disclosure` | string\|null |  | everyone | Pricing disclosure to show the human before confirming, or null. |
| `options[].cancellation_policy` | object |  | everyone | Cancellation policy for this option. |
| `options[].cancellation_policy.grace_period_seconds` | number | seconds | everyone | Free cancellation window after booking. |
| `options[].cancellation_policy.fee_minor` | number\|null | minor currency units | everyone | Fee for cancelling after the free window, in minor units; null when unknown or none. |
| `options[].cancellation_policy.currency` | string\|null |  | everyone | Currency of the fee, or null. |
| `options[].cancellation_policy.summary` | string |  | everyone | One-sentence policy summary for the human. |
| `options[].bookable_here` | boolean |  | everyone | False when this option can only be booked in the Meter app (it needs pricing features an agent cannot show). |
## RideRequestWrite

Preview or created rider booking.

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
| `ride_request` | object |  | everyone | A ride request preview or the created booking. |
| `ride_request.booking_id` | string\|null |  | everyone | Created booking id for get_ride_status; null in a preview. |
| `ride_request.booking_status` | string\|null |  | everyone | Booking status after creation (pending, confirmed …); null in a preview. |
| `ride_request.fleet_id` | string |  | everyone | Fleet being booked. |
| `ride_request.fleet_name` | string\|null |  | everyone | Fleet display name. |
| `ride_request.pickup` | object |  | everyone | Pickup. |
| `ride_request.pickup.name` | string\|null |  | everyone | Place name, or null. |
| `ride_request.pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_request.dropoff` | object\|null |  | everyone | Drop-off, or null for a metered ride without one. |
| `ride_request.dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `ride_request.dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_request.stops` | array |  | everyone | Intermediate stops in order. |
| `ride_request.stops[].name` | string\|null |  | everyone | Place name, or null. |
| `ride_request.stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_request.pickup_time` | string\|null | ISO 8601 | everyone | Requested pickup time (ISO 8601 with offset), or null for as soon as possible. |
| `ride_request.timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `ride_request.distance_meters` | number\|null | meters | everyone | Estimated route distance. |
| `ride_request.duration_seconds` | number\|null | seconds | everyone | Estimated route duration. |
| `ride_request.passengers` | number |  | everyone | Passenger count. |
| `ride_request.ride_option` | object |  | everyone | Selected ride option. |
| `ride_request.ride_option.ride_option_id` | string |  | everyone | Ride option id. |
| `ride_request.ride_option.name` | string |  | everyone | Ride option name. |
| `ride_request.ride_option.capacity` | number\|null |  | everyone | Maximum passengers, or null. |
| `ride_request.price` | object |  | everyone | Quoted price. |
| `ride_request.price.amount_minor` | number | minor currency units | everyone | Price the rider is quoted, in minor units. |
| `ride_request.price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `ride_request.price.display` | string |  | everyone | Price formatted for the human in the request locale. |
| `ride_request.price.mode` | enum |  | everyone | fixed: the quoted price is the fare; estimate: the final fare can change (for example overtime); metered: charged by the meter, the amount is an estimate. Values: `fixed`, `estimate`, `metered`. |
| `ride_request.price.disclosure` | string\|null |  | everyone | Pricing disclosure to show the human before confirming, or null. |
| `ride_request.payment` | object |  | everyone | How the rider pays. |
| `ride_request.payment.method` | enum |  | everyone | saved_card: the default card in the rider's Meter account is held and charged by the fleet; meter_checkout: the human confirms and pays on Meter's own page (nothing is booked in chat); pay_driver_after_trip: no card is needed now. Values: `saved_card`, `meter_checkout`, `pay_driver_after_trip`. |
| `ride_request.payment.card_brand` | string\|null |  | everyone | Brand of the saved card (e.g. visa), or null. |
| `ride_request.payment.card_last4` | string\|null |  | everyone | Last four digits of the saved card, or null. |
| `ride_request.cancellation_policy` | object |  | everyone | Cancellation policy. |
| `ride_request.cancellation_policy.grace_period_seconds` | number | seconds | everyone | Free cancellation window after booking. |
| `ride_request.cancellation_policy.fee_minor` | number\|null | minor currency units | everyone | Fee for cancelling after the free window, in minor units; null when unknown or none. |
| `ride_request.cancellation_policy.currency` | string\|null |  | everyone | Currency of the fee, or null. |
| `ride_request.cancellation_policy.summary` | string |  | everyone | One-sentence policy summary for the human. |
| `ride_request.payment_authorization_failed` | boolean |  | everyone | True when the booking was created but the card hold failed; send the human the finish_ride_payment link. |
| `ride_request.action_link` | object\|null |  | everyone | Where the human tracks the ride, finishes payment or checks out on Meter; null in a preview. |
| `ride_request.action_link.action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `ride_request.action_link.label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `ride_request.action_link.url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `ride_request.action_link.where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `ride_request.action_link.where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `ride_request.action_link.why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
| `ride_request.next_step` | enum |  | everyone | confirm: a preview, ask the human. send_checkout_link: nothing is booked yet; send action_link, the human confirms and pays on Meter, then check list_bookings or get_ride_status. track: booked; share action_link. finish_payment: booked but the card hold failed; send action_link. Values: `confirm`, `send_checkout_link`, `track`, `finish_payment`. |
| `ride_request.checkout_expires_at` | string\|null | ISO 8601 | everyone | When the Meter checkout link stops working (about 30 minutes); null unless next_step is send_checkout_link. |
## RideStatus

Rider view of one of their own rides.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Booking id. |
| `status` | string |  | everyone | Booking status: pending, pending_payment, confirmed, in_progress, completed, canceled … |
| `trip_state` | string |  | everyone | Rider-facing stage: payment_required, pending, dispatching, assigned, arriving, in_progress, completed, canceled or unknown. |
| `fleet_name` | string\|null |  | everyone | Fleet display name. |
| `pickup` | object |  | everyone | Pickup. |
| `pickup.name` | string\|null |  | everyone | Place name, or null. |
| `pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `dropoff` | object\|null |  | everyone | Drop-off, or null. |
| `dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `stops` | array |  | everyone | Intermediate stops. |
| `stops[].name` | string\|null |  | everyone | Place name, or null. |
| `stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `scheduled_at` | string\|null | ISO 8601 | everyone | Scheduled pickup (ISO 8601). |
| `timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `is_asap` | boolean |  | everyone | True for an as-soon-as-possible ride. |
| `price` | object\|null |  | everyone | Quoted total, or null when unknown. |
| `price.amount_minor` | number | minor currency units | everyone | Quoted total in minor units. |
| `price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `driver` | object\|null |  | everyone | Assigned driver, or null before assignment. |
| `driver.first_name` | string\|null |  | everyone | Driver first name. |
| `driver.photo_url` | string\|null |  | everyone | Driver photo URL, or null. |
| `driver.phone` | string\|null |  | everyone | Driver phone the rider may call, or null. |
| `driver.vehicle` | object\|null |  | everyone | Assigned vehicle, or null. |
| `driver.vehicle.make` | string\|null |  | everyone | Vehicle make. |
| `driver.vehicle.model` | string\|null |  | everyone | Vehicle model. |
| `driver.vehicle.color` | string\|null |  | everyone | Vehicle color. |
| `driver.vehicle.license_plate` | string\|null |  | everyone | License plate. |
| `tracking` | object |  | everyone | Live tracking; present only while the trip view provides it. |
| `tracking.status` | string |  | everyone | live, stale, not_started or unavailable. |
| `tracking.pickup_eta` | string\|null | ISO 8601 | everyone | Estimated driver arrival at pickup (ISO 8601), or null. |
| `tracking.dropoff_eta` | string\|null | ISO 8601 | everyone | Estimated arrival at drop-off (ISO 8601), or null. |
| `tracking.driver_position` | object\|null |  | everyone | Driver position while the ride is live, or null. |
| `tracking.driver_position.latitude` | number |  | everyone | Latitude in degrees. |
| `tracking.driver_position.longitude` | number |  | everyone | Longitude in degrees. |
| `tracking.driver_position.updated_at` | string\|null |  | everyone | When the position was reported. |
| `cancellation` | object\|null |  | everyone | What cancelling now would cost, or null when the ride can no longer be cancelled by the rider. |
| `cancellation.can_cancel` | boolean |  | everyone | True when the rider can cancel with cancel_booking now. |
| `cancellation.fee_minor` | number\|null | minor currency units | everyone | Fee if cancelled now, in minor units; 0 when free. |
| `cancellation.currency` | string\|null |  | everyone | Currency of the fee. |
| `cancellation.free_until` | string\|null | ISO 8601 | everyone | End of the free cancellation window (ISO 8601), or null. |
| `requires_payment_action` | boolean |  | everyone | True when the human must finish payment (bank authentication or a new card); use the finish_ride_payment link. |
| `track_url` | string\|null |  | everyone | Meter page where the human follows this ride and sees the receipt. |
| `receipt_url` | string\|null |  | everyone | Receipt page once completed (requires sign-in), or null. |
| `tip_url` | string\|null |  | everyone | Meter page where the human can tip the driver once the ride is completed, or null. A link only: nothing is charged from chat. |
## RideChangeWrite

Preview or applied change to a rider's booking.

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
| `ride_change` | object |  | everyone | A change to one of the rider's own bookings. |
| `ride_change.booking_id` | string |  | everyone | Booking id. |
| `ride_change.pickup` | object |  | everyone | Pickup after the change. |
| `ride_change.pickup.name` | string\|null |  | everyone | Place name, or null. |
| `ride_change.pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_change.dropoff` | object\|null |  | everyone | Drop-off after the change. |
| `ride_change.dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `ride_change.dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_change.stops` | array |  | everyone | Stops after the change, in order. |
| `ride_change.stops[].name` | string\|null |  | everyone | Place name, or null. |
| `ride_change.stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `ride_change.pickup_time` | string\|null | ISO 8601 | everyone | Scheduled pickup after the change (ISO 8601), or null for as soon as possible. |
| `ride_change.timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `ride_change.price_before` | object\|null |  | everyone | Fare before the change, or null when unknown. |
| `ride_change.price_before.amount_minor` | number | minor currency units | everyone | Amount in minor units. |
| `ride_change.price_before.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `ride_change.price_before.display` | string |  | everyone | Amount formatted for the human. |
| `ride_change.price_after` | object\|null |  | everyone | Fare after the change, or null when unknown. |
| `ride_change.price_after.amount_minor` | number | minor currency units | everyone | Amount in minor units. |
| `ride_change.price_after.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `ride_change.price_after.display` | string |  | everyone | Amount formatted for the human. |
| `ride_change.price_change_minor` | number\|null | minor currency units | everyone | New fare minus old fare in minor units; positive costs more. Null when unknown. |
| `ride_change.next_step` | enum |  | everyone | confirm: a preview, ask the human then confirm with proposal_id. done: applied. open_link: Meter does not apply this in chat; send the human action_link and do not confirm. finish_payment: applied, but the bank needs the human; send action_link. Values: `confirm`, `done`, `open_link`, `finish_payment`. |
| `ride_change.action_link` | object\|null |  | everyone | Booking page where the human makes or pays for the change; present for open_link and finish_payment. |
| `ride_change.action_link.action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `ride_change.action_link.label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `ride_change.action_link.url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `ride_change.action_link.where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `ride_change.action_link.where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `ride_change.action_link.why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
## RideDetailsWrite

Preview or applied notes and flight number.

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
| `ride_details` | object |  | everyone | Notes and flight number of a rider's booking. |
| `ride_details.booking_id` | string |  | everyone | Booking id. |
| `ride_details.notes` | string\|null |  | everyone | Notes the driver sees, or null. |
| `ride_details.flight_number` | string\|null |  | everyone | Flight number the pickup follows, or null. |
