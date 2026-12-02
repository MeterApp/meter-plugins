# Meter tools reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../tools.md) for all definitions.

## list_bookings

**List bookings** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `BookingPage`

List bookings (scheduled and on-demand rides) with status, scheduled time, pickup and drop-off, rider, assigned driver, ride option and upfront estimate. scope auto picks the widest view the caller has: fleet-wide for owners/admins, own assigned rides for drivers (including solo drivers with no fleet), own booked rides for riders. Filter by status, and by scheduled time with before/after; page with cursor (a scheduled-time cursor) and limit. Pending-payment bookings are hidden unless requested in status. For a full timeline of one booking call get_booking_audit_log.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `scope` | "auto" \| "fleet" \| "driver" \| "rider" | no | `"auto"` | auto (default): fleet-wide for owners/admins, own assigned bookings for drivers, own rides for riders. fleet: all bookings of the fleet (owners/admins). driver: bookings assigned to the caller. rider: bookings the caller booked as a rider. |
| `status` | array of "pending" \| "confirmed" \| "in_progress" \| "completed" \| "canceled" \| "pending_payment" | no |  | Only bookings in these statuses. Default: every status except pending_payment. |
| `after` | string | no |  | Only bookings scheduled after this time. |
| `before` | string | no |  | Only bookings scheduled before this time. |
| `sort` | "asc" \| "desc" | no | `"desc"` | Order by scheduled time; desc = newest first. |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"list_bookings","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","status":["pending","confirmed"],"after":"2026-09-11T00:00:00Z","sort":"asc"}}
```
## get_booking

**Get one booking** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `Booking`

Fetch one booking by id with the same fields as list_bookings plus notes, flight number, cancellation reason and the linked trip id once completed. Allowed for owners/admins and members of the fleet, the assigned driver, and the rider who booked it; anyone else gets not-found. Rider contact details appear only for fleet owners/admins, the assigned driver, and the rider themselves. Use list_bookings to discover ids.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking id from list_bookings. |

Example:

```json
{"name":"get_booking","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333"}}
```
## get_booking_audit_log

**Get booking timeline** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `BookingAuditLog`

Return the redacted activity timeline of one booking, newest first: status changes, driver assignments, edits to time or route, payment events and notifications sent, each with a timestamp, title, one-line summary, the ROLE of who acted (owner, admin, driver, fleet_member, rider or system; never a name or id) and redacted field-level before/after values. Allowed for the same viewers as get_booking. Use it to answer "what happened to this booking and when"; use get_booking for the current state.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking id from list_bookings or get_booking. |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"get_booking_audit_log","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","limit":20}}
```
## update_booking_settings

**Update booking settings** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingSettingsWrite`

Change a fleet's booking policy: dispatch mode (manual, all online drivers, auto-dispatch), payment mode (card when booking, or pay the driver after the trip), minimum lead time, hourly-booking slot size and minimum duration, rider cancellation fee fraction/minimum and free-cancellation grace period, driver cancellation reasons/fee mode/no-show wait/post-pickup rule, and owner booking emails. Owners and admins only, also while the fleet is still completing setup (a fleet whose billing has lapsed returns fleet_not_operational). Send only the fields to change; values outside the allowed sets are rejected. Call with dry_run: true first to preview. Creates the booking settings record when the fleet has none yet. Not for fares or ride options (use update_ride_option).

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `availability` | array of object | no |  | Weekly booking hours in fleet timezone. Omitted days become open all day; the last duplicate day wins. Preview shows the normalized full week. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `dispatch_mode` | "NONE" \| "ALL_ONLINE_DRIVERS" \| "AUTO_DISPATCH" | no |  | NONE: dispatcher assigns manually; ALL_ONLINE_DRIVERS: offer to every online driver; AUTO_DISPATCH: nearest available driver. |
| `payment_mode` | "disabled" \| "payments_optional" \| "pre_payment_required" | no |  | pre_payment_required: riders add a card when they book, authorized before pickup; payments_optional: no card at booking, riders pay the driver after the trip; disabled: deprecated alias, stored as payments_optional. |
| `min_lead_time_seconds` | integer | no |  | Minimum notice between booking and pickup, in seconds (0 to 30 days). |
| `time_slot_minutes` | 15 \| 30 \| 45 \| 60 \| null | no |  | Hourly-booking slot size: 15, 30, 45 or 60. Null to unset. |
| `minimum_duration_minutes` | integer \| null | no |  | Minimum length of an hourly booking in minutes; must be a multiple of time_slot_minutes and at least one slot. Null to unset. |
| `cancellation_fee_fraction` | number | no |  | Rider cancellation fee as a fraction of the fare, 0 to 1. |
| `cancellation_fee_minimum_unit_amount` | integer | no |  | Minimum rider cancellation fee in minor currency units (e.g. 500 = $5.00). |
| `cancellation_grace_period_seconds` | 0 \| 300 \| 600 \| 1800 \| 3600 \| 21600 \| 43200 \| 86400 | no |  | Free-cancellation window after booking: 0, 300, 600, 1800, 3600, 21600, 43200 or 86400 seconds. |
| `driver_cancellation_allowed_reasons` | array of "vehicle_issue" \| "safety" \| "payment_dispute" \| "address_unreachable" \| "rider_request" \| "driver_other" | no |  | Reasons a driver may choose when cancelling an accepted booking. |
| `driver_cancellation_fee_mode` | "none" \| "standard_cancellation_fee" \| "support_review" | no |  | none: no fee when a driver cancels; standard_cancellation_fee: charge the standard fee; support_review: Meter support decides. |
| `driver_no_show_grace_period_seconds` | 0 \| 60 \| 180 \| 300 \| 600 \| 900 | no |  | How long a driver waits at pickup before reporting a no-show: 0, 60, 180, 300, 600 or 900 seconds. |
| `driver_post_pickup_cancellation_mode` | "disabled" \| "driver_cancel" \| "support_approval" | no |  | disabled: drivers cannot cancel after pickup; driver_cancel: they can; support_approval: Meter support must approve. |
| `owner_booking_email_enabled` | boolean | no |  | Email the fleet owner about each new booking. |

Example:

```json
{"name":"update_booking_settings","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","dry_run":true,"min_lead_time_seconds":3600,"cancellation_grace_period_seconds":600,"payment_mode":"pre_payment_required"}}
```
## assign_booking

**Assign a booking driver** · personas: `fleet_owner, fleet_admin` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingChangeWrite`

Assign a current fleet driver to an existing booking. Owners and admins only. Preview with dry_run, show the scheduled time and old/new driver, then apply the saved proposal_id with identical arguments. Retains the rider's payment requirement; never charges, authorizes a card or creates a booking. Current status, schedule and assignment must still match the preview.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking from get_booking or list_bookings. |
| `driver_id` | string (uuid) | yes |  | Current driver member of the booking fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"assign_booking","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","driver_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## unassign_booking

**Remove a booking driver assignment** · personas: `fleet_owner, fleet_admin` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingChangeWrite`

Remove the driver assignment from a fleet booking. Owners and admins only. Preview with dry_run: true, showing the scheduled time and current driver before applying the saved proposal. Preserves payment state and does not cancel the booking, charge or refund. Cannot change an in-progress or terminal booking.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking whose driver assignment should be removed. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"unassign_booking","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","dry_run":true}}
```
## update_booking

**Change a booking rider** · personas: `fleet_owner, fleet_admin, fleet_driver, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingChangeWrite`

Change only the existing rider attached to a pending or confirmed booking. Fleet owners/admins, the assigned driver, or the solo booking owner may do this. The selected rider must already belong to that fleet or solo account. Cannot edit a booking with an authorized prepayment. Preview with dry_run: true, showing old/new rider and scheduled time, then confirm the saved proposal. Schedule, route, prices, payments and booking creation are not supported by this tool; use the booking console for those.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking to edit. |
| `rider_id` | string (uuid) | yes |  | Existing rider belonging to the booking fleet or solo driver's customers. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"update_booking","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","rider_id":"55555555-5555-4555-8555-555555555555","dry_run":true}}
```
## send_payment_reminder

**Send a booking payment reminder** · personas: `fleet_owner, fleet_admin` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingPaymentReminderWrite`

Queue the existing native rider payment reminder for a pending-payment booking. Current fleet owners/admins only. Preview with dry_run: true and confirm the saved proposal. At most three new reminders per booking per UTC calendar day; exact proposal replay does not consume another slot or send again. Delivery is pending; started/unknown delivery is never automatically retried.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Pending-payment booking whose rider should be reminded. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"send_payment_reminder","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","dry_run":true}}
```
## list_booking_blocks

**List booking blocks** · personas: `solo_driver, fleet_admin, fleet_owner` · read-only · returns `BookingBlockList`

Read dated closures and active indefinite pauses on your personal booking calendar or a fleet calendar you administer. Use before editing or removing a block.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "individual" \| "fleet" | yes |  | Use individual for your own booking calendar or fleet for a fleet you administer. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `from` | string (date-time) | no |  | Include blocks ending after this instant. Defaults to now. |
| `to` | string (date-time) | no |  | Include blocks starting before this instant. |

Example:

```json
{"name":"list_booking_blocks","arguments":{"scope":"fleet"}}
```
## save_booking_block

**Save a booking block or pause** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingBlockWrite`

Add or edit a calendar block for a dated closure or pause new bookings until resumed. Use dry_run: true and confirm the saved proposal before applying. Existing bookings keep their reservations.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "individual" \| "fleet" | yes |  | Use individual for your own booking calendar or fleet for a fleet you administer. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `block_id` | string (uuid) | no |  | A block ID from list_booking_blocks. Omit to create. |
| `all_day` | boolean | yes |  | True to block local dates. False to specify instants or pause indefinitely. |
| `date_start` | string (date) | no |  | First local date to block, inclusive. |
| `date_end` | string (date) | no |  | Last local date to block, inclusive. |
| `starts_at` | string (date-time) | no |  | Start instant with offset for a timed block. Omit for an immediate pause. |
| `ends_at` | string (date-time) \| null | no |  | Exclusive end for a timed block. Null pauses bookings until resumed. |
| `timezone` | string | no |  | IANA timezone. Defaults to the calendar's saved timezone. |
| `note` | string \| null | no |  | Private note. Null clears the note; omission preserves it. |

Example:

```json
{"name":"save_booking_block","arguments":{"scope":"fleet","all_day":false,"ends_at":null,"dry_run":true}}
```
## remove_booking_block

**Remove a booking block or pause** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingBlockWrite`

Remove an upcoming closure or resume new bookings by removing the indefinite pause. Use dry_run: true and confirm the saved proposal before applying. Existing bookings keep their reservations.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "individual" \| "fleet" | yes |  | Use individual for your own booking calendar or fleet for a fleet you administer. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `block_id` | string (uuid) | yes |  | Block ID from list_booking_blocks. Removing the indefinite pause resumes bookings. |

Example:

```json
{"name":"remove_booking_block","arguments":{"scope":"fleet","block_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## accept_booking

**Accept a booking** · personas: `fleet_owner, fleet_admin, fleet_driver, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingLifecycleWrite`

Take a booking as its driver, as the driver app's Accept does: a fleet member claims an unassigned fleet booking, and a solo driver confirms their own. Preview with dry_run: true, show the scheduled time and pickup, then confirm the saved proposal_id with identical arguments. Refused when another driver already holds the booking; owners/admins assign other drivers with assign_booking. Never starts the trip, charges or authorizes a card.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking from list_bookings or get_booking. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"accept_booking","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","dry_run":true}}
```
## record_booking_progress

**Record a step to the pickup** · personas: `fleet_owner, fleet_admin, fleet_driver, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingLifecycleWrite`

Record the next driver step on a started booking: enroute_to_pickup, arrived_at_pickup or picked_up, the same steps as the driver app's buttons; the rider is told and the driver app follows within seconds. Only the assigned driver, the solo booking owner or a fleet owner/admin. The trip must already be started in the driver app (starting needs live GPS and stays there). Preview with dry_run: true, then confirm the saved proposal_id with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking from list_bookings or get_booking. |
| `step` | "enroute_to_pickup" \| "arrived_at_pickup" \| "picked_up" | yes |  | enroute_to_pickup: driving to the rider. arrived_at_pickup: waiting at the pickup. picked_up: the rider is in the car. Steps go in this order on a started trip. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"record_booking_progress","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","dry_run":true,"step":"arrived_at_pickup"}}
```
## change_booking_pickup_time

**Change a booking's pickup time** · personas: `fleet_owner, fleet_admin, fleet_driver, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `BookingLifecycleWrite`

Move a pending or confirmed booking to a new pickup time, as Edit pickup time in the driver app and console does. The fare is re-estimated for the new time; when the price rises the rider must accept it first and the booking keeps its old time until then (rider_confirmation_pending). Refused when the time is outside booking hours or clashes with another booking. The assigned driver, the solo booking owner or a fleet owner/admin. Preview with dry_run: true showing old and new time, then confirm the saved proposal_id with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Booking from list_bookings or get_booking. |
| `scheduled_time` | string (date-time) | yes |  | New pickup time, ISO 8601 with offset, e.g. "2026-11-02T08:30:00-05:00". |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"change_booking_pickup_time","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","dry_run":true,"scheduled_time":"2026-11-02T08:30:00-05:00"}}
```
## list_dispatch_offers

**List dispatch offers** · personas: `fleet_owner, fleet_admin, fleet_driver` · read-only · returns `DispatchOffers`

Rides realtime dispatch is offering the caller right now, with pickup, distance, timing and expected payout. Offers expire quickly (expires_at); answer one with respond_to_dispatch_offer. Empty when nothing is waiting. Fleet members only.

No arguments.

Example:

```json
{"name":"list_dispatch_offers","arguments":{}}
```
## respond_to_dispatch_offer

**Answer a dispatch offer** · personas: `fleet_owner, fleet_admin, fleet_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `DispatchOfferWrite`

Accept or decline a ride realtime dispatch offered the caller, as the driver app's offer card does. accept assigns the booking to the caller; decline passes it to the next driver. Preview with dry_run: true showing the pickup and expiry, then confirm the saved proposal_id with identical arguments before expires_at. An offer that expired or went to someone else is refused.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dispatch_id` | string (uuid) | yes |  | Offer from list_dispatch_offers. |
| `response` | "accept" \| "decline" | yes |  | accept: take the booking. decline: pass, so dispatch offers it to the next driver. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"respond_to_dispatch_offer","arguments":{"dispatch_id":"66666666-6666-4666-8666-666666666666","response":"accept","dry_run":true}}
```
## list_customers

**List customers** · personas: `fleet_owner, fleet_admin, solo_driver` · read-only · returns `CustomerPage`

Riders who have booked with a fleet, most recent booking first, with name, phone and email as the web console's Customers page shows them. Fleet owners/admins of an operational fleet; a solo driver sees their own customers. Fleet drivers get a permission error. Filter with query; page with cursor and limit. Use rider_id with get_customer, update_booking or quotes.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet whose customers to list (owners/admins). Omit as a solo driver to list your own customers. |
| `query` | string | no |  | Only customers whose name, phone or email contains this text. |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"list_customers","arguments":{"query":"garcia"}}
```
## get_customer

**Get a customer** · personas: `fleet_owner, fleet_admin, solo_driver` · read-only · returns `CustomerDetail`

One rider who has booked with the fleet (or with the calling solo driver): name, phone, email, first and last booking, and up to 20 recent bookings to open with get_booking. Fleet owners/admins of an operational fleet, or the solo driver. A rider who never booked with that fleet is not found.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `rider_id` | string (uuid) | yes |  | Customer from list_customers. |
| `fleet_id` | string (uuid) | no |  | Fleet the customer booked with (owners/admins). Omit as a solo driver. |

Example:

```json
{"name":"get_customer","arguments":{"rider_id":"55555555-5555-4555-8555-555555555555"}}
```
## create_booking

**Book a ride for a customer** · personas: `fleet_owner, fleet_admin` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `OperatorBookingWrite`

Create a fleet booking on behalf of a customer, as the console's Create booking flow does: pickup, drop-off, stops, pickup time (or ASAP), ride option, passengers, driver notes, flight number, and optionally a driver to assign. The customer is an existing rider_id or a phone/email (a new phone number creates the customer). Call with dry_run: true first and show the human the quoted fare, route, time, customer and how the customer is told (SMS/email confirmation with a tracking link); then repeat the same arguments with proposal_id. Payment: nothing is charged at booking, the customer pays the driver after the ride (cash, card in person or invoice). For upfront payment through a Meter link, a custom price, or a solo driver's own booking, use create_quote, then price_quote / send_quote / book_quote. Fleet owners/admins only. Cancel through the Meter booking console.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `rider_id` | string (uuid) | no |  | Existing customer from list_customers. Use this or customer. |
| `customer` | object | no |  | Customer by phone (found or created and added to your customers) or by email (existing riders only). Use this or rider_id. |
| `pickup` | string \| object | yes |  | Pickup: an address/place text (resolved server-side; ambiguous text is refused) or a place with coordinates. |
| `dropoff` | string \| object | no |  | Drop-off; required unless service_type is METERED. |
| `stops` | array of string \| object | no |  | Up to 10 intermediate stops, in order. |
| `pickup_time` | string (date-time) | no |  | Pickup time, ISO 8601 with offset. Omit for as soon as possible. |
| `passengers` | integer | no | `1` | Passenger count (default 1). |
| `ride_option_id` | string (uuid) | no |  | Ride option from get_fleet or quote_booking; omit for the recommended one. |
| `service_type` | "POINT_TO_POINT" \| "METERED" | no |  | POINT_TO_POINT (fixed price, default) or METERED. Omitted: metered when the fleet has no fixed-price option for the trip. |
| `notes` | string | no |  | Notes for the driver (gate code, luggage …). |
| `flight_number` | string | no |  | Flight number for an airport pickup. |
| `driver_id` | string (uuid) | no |  | Fleet driver (list_fleet_members) to assign right away; omit to leave it to dispatch. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"create_booking","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","customer":{"first_name":"Maria","last_name":"Garcia","phone":"+15551234567"},"pickup":"JFK Terminal 4","dropoff":{"latitude":40.7128,"longitude":-74.006,"name":"Hotel"},"pickup_time":"2026-11-02T08:30:00-05:00","dry_run":true}}
```
## book_quote

**Book a quote now (create booking from quote)** · personas: `fleet_owner, fleet_admin, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteBookingConversionWrite`

Turn a draft or open quote into a booking without waiting for the customer to accept it, as the console's Create booking action on a quote does. Keeps the quote's route, time and price (including a custom price set with price_quote). Nothing is charged: the customer pays the driver after the ride. Optionally assign a fleet driver. Fleet owners/admins and solo drivers (their own quotes). Preview with dry_run: true and show the price and pickup time, then confirm with proposal_id. To have the customer pay upfront, send_quote instead and let them accept and pay on the link.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Draft or open quote from list_quotes. |
| `driver_id` | string (uuid) | no |  | Fleet driver to assign the booking to (fleet quotes only). |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"book_quote","arguments":{"quote_id":"22222222-2222-4222-8222-222222222222","dry_run":true}}
```
