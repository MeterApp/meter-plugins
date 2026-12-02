# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## RideRequest

A ride request preview or the created booking.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string\|null |  | everyone | Created booking id for get_ride_status; null in a preview. |
| `booking_status` | string\|null |  | everyone | Booking status after creation (pending, confirmed …); null in a preview. |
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
| `passengers` | number |  | everyone | Passenger count. |
| `ride_option` | object |  | everyone | Selected ride option. |
| `ride_option.ride_option_id` | string |  | everyone | Ride option id. |
| `ride_option.name` | string |  | everyone | Ride option name. |
| `ride_option.capacity` | number\|null |  | everyone | Maximum passengers, or null. |
| `price` | object |  | everyone | Quoted price. |
| `price.amount_minor` | number | minor currency units | everyone | Price the rider is quoted, in minor units. |
| `price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `price.display` | string |  | everyone | Price formatted for the human in the request locale. |
| `price.mode` | enum |  | everyone | fixed: the quoted price is the fare; estimate: the final fare can change (for example overtime); metered: charged by the meter, the amount is an estimate. Values: `fixed`, `estimate`, `metered`. |
| `price.disclosure` | string\|null |  | everyone | Pricing disclosure to show the human before confirming, or null. |
| `payment` | object |  | everyone | How the rider pays. |
| `payment.method` | enum |  | everyone | saved_card: the default card in the rider's Meter account is held and charged by the fleet; meter_checkout: the human confirms and pays on Meter's own page (nothing is booked in chat); pay_driver_after_trip: no card is needed now. Values: `saved_card`, `meter_checkout`, `pay_driver_after_trip`. |
| `payment.card_brand` | string\|null |  | everyone | Brand of the saved card (e.g. visa), or null. |
| `payment.card_last4` | string\|null |  | everyone | Last four digits of the saved card, or null. |
| `cancellation_policy` | object |  | everyone | Cancellation policy. |
| `cancellation_policy.grace_period_seconds` | number | seconds | everyone | Free cancellation window after booking. |
| `cancellation_policy.fee_minor` | number\|null | minor currency units | everyone | Fee for cancelling after the free window, in minor units; null when unknown or none. |
| `cancellation_policy.currency` | string\|null |  | everyone | Currency of the fee, or null. |
| `cancellation_policy.summary` | string |  | everyone | One-sentence policy summary for the human. |
| `payment_authorization_failed` | boolean |  | everyone | True when the booking was created but the card hold failed; send the human the finish_ride_payment link. |
| `action_link` | object\|null |  | everyone | Where the human tracks the ride, finishes payment or checks out on Meter; null in a preview. |
| `action_link.action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `action_link.label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `action_link.url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `action_link.where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `action_link.where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `action_link.why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
| `next_step` | enum |  | everyone | confirm: a preview, ask the human. send_checkout_link: nothing is booked yet; send action_link, the human confirms and pays on Meter, then check list_bookings or get_ride_status. track: booked; share action_link. finish_payment: booked but the card hold failed; send action_link. Values: `confirm`, `send_checkout_link`, `track`, `finish_payment`. |
| `checkout_expires_at` | string\|null | ISO 8601 | everyone | When the Meter checkout link stops working (about 30 minutes); null unless next_step is send_checkout_link. |
## BookingCancellation

Minimal committed booking cancellation; never proof of provider money movement.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `outcome` | enum |  | everyone | The booking cancellation committed; provider settlement is separate. Values: `cancellation_committed`. |
| `settlement` | enum |  | everyone | Financial/provider settlement was queued, not confirmed. Read get_booking for current handoff state. Values: `pending`. |
| `fee_unit_amount` | number |  | everyone | Approved cancellation fee in the explicit currency's minor units; not proof of a charge. |
| `currency_code` | string |  | everyone | Supported currency of the approved fee. |
## BookingPaymentReminder

Minimal queued reminder; never proof of remote delivery.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `outcome` | enum |  | everyone | One bounded rider reminder was queued. Values: `reminder_queued`. |
| `delivery` | enum |  | everyone | Delivery was queued, not confirmed; ambiguous delivery is never automatically resent. Values: `pending`. |
## BookingPaymentReminderWrite

Preview or queued booking payment reminder.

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
| `booking_action` | object |  | everyone | Minimal queued reminder; never proof of remote delivery. |
| `booking_action.booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `booking_action.outcome` | enum |  | everyone | One bounded rider reminder was queued. Values: `reminder_queued`. |
| `booking_action.delivery` | enum |  | everyone | Delivery was queued, not confirmed; ambiguous delivery is never automatically resent. Values: `pending`. |
## BookingChange

Immutable minimal booking outcome; read current details with get_booking.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `status` | enum |  | everyone | Booking status frozen at command completion. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `assigned_driver_id` | string\|null |  | everyone | Assigned driver at completion, or null when unassigned. |
| `rider_id` | string\|null |  | everyone | Rider attached at completion, or null when absent. |
## BookingChangeWrite

Preview or confirmed saved booking change with immutable outcome.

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
| `booking` | object |  | everyone | Immutable minimal booking outcome; read current details with get_booking. |
| `booking.booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `booking.status` | enum |  | everyone | Booking status frozen at command completion. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `booking.assigned_driver_id` | string\|null |  | everyone | Assigned driver at completion, or null when unassigned. |
| `booking.rider_id` | string\|null |  | everyone | Rider attached at completion, or null when absent. |
## BookingLifecycle

Immutable minimal outcome of a driver or dispatcher booking step; read current details with get_booking.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `event` | enum |  | everyone | What this command recorded on the booking. Values: `accepted`, `enroute_to_pickup`, `arrived_at_pickup`, `picked_up`, `completed`, `no_show_reported`, `pickup_time_changed`. |
| `status` | enum |  | everyone | Booking status frozen at command completion. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `assigned_driver_id` | string\|null |  | everyone | Assigned driver at completion, or null when unassigned. |
| `scheduled_time` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `trip_id` | string\|null |  | everyone | Trip created by completion, for get_trip; null for every other event. |
| `rider_confirmation_pending` | boolean |  | everyone | True when a new pickup time changed the price and the rider must accept it before it takes effect; the booking keeps its old time until then. |
## BookingLifecycleWrite

Preview or confirmed saved booking step with immutable outcome.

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
| `booking` | object |  | everyone | Immutable minimal outcome of a driver or dispatcher booking step; read current details with get_booking. |
| `booking.booking_id` | string |  | everyone | Booking identifier for get_booking. |
| `booking.event` | enum |  | everyone | What this command recorded on the booking. Values: `accepted`, `enroute_to_pickup`, `arrived_at_pickup`, `picked_up`, `completed`, `no_show_reported`, `pickup_time_changed`. |
| `booking.status` | enum |  | everyone | Booking status frozen at command completion. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `booking.assigned_driver_id` | string\|null |  | everyone | Assigned driver at completion, or null when unassigned. |
| `booking.scheduled_time` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `booking.trip_id` | string\|null |  | everyone | Trip created by completion, for get_trip; null for every other event. |
| `booking.rider_confirmation_pending` | boolean |  | everyone | True when a new pickup time changed the price and the rider must accept it before it takes effect; the booking keeps its old time until then. |
## DispatchOffer

A ride offered to the calling driver by realtime dispatch. Offers expire within seconds to minutes.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `dispatch_id` | string |  | everyone | Offer to answer with respond_to_dispatch_offer. |
| `booking_id` | string |  | everyone | Offered booking, for get_booking. |
| `status` | enum |  | everyone | pending: waiting for this driver; accepted/declined: answered; expired: the driver did not answer in time; cancelled: withdrawn because the booking went to someone else or stopped waiting for a driver. Values: `pending`, `accepted`, `declined`, `expired`, `cancelled`. |
| `expires_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `scheduled_time` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `pickup` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `dropoff` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `pickup_distance_meters` | number\|null | meters | everyone | Driving distance from the driver to the pickup when offered. |
| `pickup_duration_seconds` | number\|null | seconds | everyone | Driving time from the driver to the pickup when offered. |
| `trip_distance_meters` | number\|null | meters | everyone | Pickup-to-drop-off route distance. |
| `trip_duration_seconds` | number\|null | seconds | everyone | Pickup-to-drop-off route duration. |
| `expected_payout` | number\|null | minor currency units | everyone | What the driver is expected to earn after fees and fleet share, in minor units; null when unknown. |
| `currency` | string\|null |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
## DispatchOffers

Pending dispatch offers.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The caller's offers that are still waiting for an answer; empty when none. |
| `items[].dispatch_id` | string |  | everyone | Offer to answer with respond_to_dispatch_offer. |
| `items[].booking_id` | string |  | everyone | Offered booking, for get_booking. |
| `items[].status` | enum |  | everyone | pending: waiting for this driver; accepted/declined: answered; expired: the driver did not answer in time; cancelled: withdrawn because the booking went to someone else or stopped waiting for a driver. Values: `pending`, `accepted`, `declined`, `expired`, `cancelled`. |
| `items[].expires_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `items[].scheduled_time` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `items[].pickup` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `items[].pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].dropoff` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `items[].dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].pickup_distance_meters` | number\|null | meters | everyone | Driving distance from the driver to the pickup when offered. |
| `items[].pickup_duration_seconds` | number\|null | seconds | everyone | Driving time from the driver to the pickup when offered. |
| `items[].trip_distance_meters` | number\|null | meters | everyone | Pickup-to-drop-off route distance. |
| `items[].trip_duration_seconds` | number\|null | seconds | everyone | Pickup-to-drop-off route duration. |
| `items[].expected_payout` | number\|null | minor currency units | everyone | What the driver is expected to earn after fees and fleet share, in minor units; null when unknown. |
| `items[].currency` | string\|null |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
## DispatchOfferWrite

Preview or confirmed answer to a dispatch offer.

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
| `dispatch_offer` | object |  | everyone | A ride offered to the calling driver by realtime dispatch. Offers expire within seconds to minutes. |
| `dispatch_offer.dispatch_id` | string |  | everyone | Offer to answer with respond_to_dispatch_offer. |
| `dispatch_offer.booking_id` | string |  | everyone | Offered booking, for get_booking. |
| `dispatch_offer.status` | enum |  | everyone | pending: waiting for this driver; accepted/declined: answered; expired: the driver did not answer in time; cancelled: withdrawn because the booking went to someone else or stopped waiting for a driver. Values: `pending`, `accepted`, `declined`, `expired`, `cancelled`. |
| `dispatch_offer.expires_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `dispatch_offer.scheduled_time` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `dispatch_offer.pickup` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `dispatch_offer.pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `dispatch_offer.pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `dispatch_offer.dropoff` | object\|null |  | everyone | A pickup or drop-off place. Coordinates and raw GPS are never exposed here. |
| `dispatch_offer.dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `dispatch_offer.dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `dispatch_offer.pickup_distance_meters` | number\|null | meters | everyone | Driving distance from the driver to the pickup when offered. |
| `dispatch_offer.pickup_duration_seconds` | number\|null | seconds | everyone | Driving time from the driver to the pickup when offered. |
| `dispatch_offer.trip_distance_meters` | number\|null | meters | everyone | Pickup-to-drop-off route distance. |
| `dispatch_offer.trip_duration_seconds` | number\|null | seconds | everyone | Pickup-to-drop-off route duration. |
| `dispatch_offer.expected_payout` | number\|null | minor currency units | everyone | What the driver is expected to earn after fees and fleet share, in minor units; null when unknown. |
| `dispatch_offer.currency` | string\|null |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
## Customer

A rider who has booked with the fleet (or with a solo driver). Contact fields follow the web console's customer list.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `rider_id` | string |  | everyone | Rider id for get_customer, update_booking or quotes. |
| `first_name` | string\|null |  | everyone | Rider first name, or null. |
| `last_name` | string\|null |  | everyone | Rider last name, or null. |
| `phone` | string\|null |  | owner, admin, self | Rider phone (E.164), or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `email` | string\|null |  | owner, admin, self | Rider email, or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `first_seen_at` | string | ISO 8601 | everyone | When the rider first booked with this fleet or driver. |
| `last_booking_at` | string\|null | ISO 8601 | everyone | When the rider last booked, or null. |
## CustomerPage

Customers, most recent booking first.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].rider_id` | string |  | everyone | Rider id for get_customer, update_booking or quotes. |
| `items[].first_name` | string\|null |  | everyone | Rider first name, or null. |
| `items[].last_name` | string\|null |  | everyone | Rider last name, or null. |
| `items[].phone` | string\|null |  | owner, admin, self | Rider phone (E.164), or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `items[].email` | string\|null |  | owner, admin, self | Rider email, or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `items[].first_seen_at` | string | ISO 8601 | everyone | When the rider first booked with this fleet or driver. |
| `items[].last_booking_at` | string\|null | ISO 8601 | everyone | When the rider last booked, or null. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## CustomerDetail

One customer with their recent bookings.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `customer` | object |  | everyone | A rider who has booked with the fleet (or with a solo driver). Contact fields follow the web console's customer list. |
| `customer.rider_id` | string |  | everyone | Rider id for get_customer, update_booking or quotes. |
| `customer.first_name` | string\|null |  | everyone | Rider first name, or null. |
| `customer.last_name` | string\|null |  | everyone | Rider last name, or null. |
| `customer.phone` | string\|null |  | owner, admin, self | Rider phone (E.164), or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `customer.email` | string\|null |  | owner, admin, self | Rider email, or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `customer.first_seen_at` | string | ISO 8601 | everyone | When the rider first booked with this fleet or driver. |
| `customer.last_booking_at` | string\|null | ISO 8601 | everyone | When the rider last booked, or null. |
| `recent_bookings` | array |  | everyone | Up to 20 of the rider's bookings with this fleet or driver, newest first. |
| `recent_bookings[].booking_id` | string |  | everyone | Booking id for get_booking. |
| `recent_bookings[].status` | enum |  | everyone | Booking status. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `recent_bookings[].scheduled_time` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
