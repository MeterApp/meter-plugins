# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## TripNoteWrite

Preview or confirmed trip note change.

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
| `trip_note` | object |  | everyone | A trip's private internal note. |
| `trip_note.trip_id` | string |  | everyone | Trip id, for get_trip. |
| `trip_note.internal_note` | string\|null |  | owner, admin, self | Private note seen only by the trip's driver and fleet owners/admins; null when cleared. |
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
## EarningsSummary

Result of get_earnings: Meter Pay payouts, not cash collected. Use get_accounting_summary for the full ledger.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `scope` | enum |  | everyone | "me": your own payouts; "fleet": every payout to the fleet and its members. Values: `me`, `fleet`. |
| `fleet_id` | string\|null |  | everyone | Fleet id when scope is "fleet"; otherwise null. |
| `start_date` | string |  | everyone | Inclusive period start (ISO 8601). |
| `end_date` | string |  | everyone | Exclusive period end (ISO 8601). |
| `granularity` | enum |  | everyone | Bucket size of time_series. Values: `day`, `week`. |
| `fallback_currency` | string |  | everyone | Currency assumed for payouts without an explicit currency. |
| `totals` | array |  | everyone | Totals per currency over the whole period. |
| `totals[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `totals[].net_amount_minor` | number | minor currency units | everyone | Net amount paid out (after platform fees) in this currency. |
| `totals[].transfer_count` | number |  | everyone | Number of payouts making up the amount. |
| `time_series` | array |  | everyone | Per-bucket amounts, oldest first. |
| `time_series[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `time_series[].net_amount_minor` | number | minor currency units | everyone | Net amount paid out (after platform fees) in this currency. |
| `time_series[].transfer_count` | number |  | everyone | Number of payouts making up the amount. |
| `time_series[].period` | string |  | everyone | Bucket start as an ISO date (day granularity) or ISO week start (week granularity). |
| `members` | array\|null |  | owner, admin | Per-member breakdown when scope is "fleet" and the caller is owner/admin; otherwise null. |
| `members[].member_id` | string |  | everyone | Opaque member id (profile id). |
| `members[].display_name` | string\|null |  | everyone | Member display name, or null. |
| `members[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `members[].net_amount_minor` | number | minor currency units | everyone | Net amount paid out to this member in the period. |
| `members[].transfer_count` | number |  | everyone | Number of payouts to this member in the period. |
## TaxSummary

Tax amounts from native scalar trip pricing. Advanced fare models are omitted and mark the report incomplete.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `start_date` | string |  | everyone | Inclusive ISO period start. |
| `end_date` | string |  | everyone | Exclusive ISO period end. |
| `complete` | boolean |  | everyone | False when the report excludes rows. Narrow the period before treating totals as complete. |
| `fleet_id` | string\|null |  | everyone | Fleet constraint, otherwise null. |
| `driver_id` | string\|null |  | everyone | Driver constraint, otherwise all authorized fleet drivers. |
| `included_trip_count` | number |  | everyone | Trips included in these totals. |
| `skipped_trip_count` | number |  | everyone | Fetched trips with missing fares, unsupported fare models/currencies or unusable prices. |
| `assumed_currency_count` | number |  | everyone | Included trips whose missing currency used the console USD fallback. |
| `totals` | array |  | everyone | Saved-trip price totals, separately by currency. These are not a tax filing or a settlement report. |
| `totals[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `totals[].currency_fraction_digits` | number |  | everyone | Number of decimal places in this currency; minor amounts use this exponent. |
| `totals[].taxable_fare_minor` | number | minor currency units | everyone | Discounted taxable fare in minor currency units. |
| `totals[].tax_collected_minor` | number | minor currency units | everyone | Collected trip tax in minor currency units. |
| `totals[].non_taxable_income_minor` | number | minor currency units | everyone | Income outside the taxable subtotal in minor currency units. |
| `totals[].trip_count` | number |  | everyone | Included trips in this currency. |
## MileageReport

Native Mileage tracker classifications. No location traces or assumed tax deduction rate.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `start_date` | string |  | everyone | Inclusive ISO period start. |
| `end_date` | string |  | everyone | Exclusive ISO period end. |
| `complete` | boolean |  | everyone | False when the report excludes rows. Narrow the period before treating totals as complete. |
| `fleet_id` | string\|null |  | everyone | Fleet constraint, otherwise null. |
| `driver_id` | string\|null |  | everyone | Driver constraint, otherwise all authorized fleet drivers. |
| `trip_count` | number |  | everyone | Included non-excluded mileage records. |
| `total_meters` | number |  | everyone | Included tracked distance in meters. |
| `business_meters` | number |  | everyone | Business classified distance in meters. |
| `commute_meters` | number |  | everyone | Commute classified distance in meters. |
| `fleet_online_meters` | number |  | everyone | Fleet online classified distance in meters. |
| `personal_meters` | number |  | everyone | Personal classified distance in meters. |
| `unclassified_meters` | number |  | everyone | Distance without a confirmed classification in meters. |
| `excluded_meters` | number |  | everyone | Excluded distance in meters. |
| `review_count` | number |  | everyone | Mileage records still needing review. |
## AccountingSummary

Result of get_accounting_summary (owners/admins). Full ledger view: cash, card, payouts and balances.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | The fleet. |
| `start_date` | string\|null |  | everyone | Inclusive period start (ISO 8601), or null for all time. |
| `end_date` | string\|null |  | everyone | Exclusive period end (ISO 8601), or null for now. |
| `distance_unit` | enum |  | everyone | Unit used for per-distance rates (totals stay in meters). Values: `mile`, `kilometer`. |
| `trip_count` | number |  | everyone | Trips in the period across currencies. |
| `by_currency` | array |  | everyone | Fleet-wide rollups per currency. |
| `by_currency[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `by_currency[].trip_count` | number |  | everyone | Trips in this currency in the period. |
| `by_currency[].paid_trip_count` | number |  | everyone | Trips marked paid (any channel). |
| `by_currency[].voided_trip_count` | number |  | everyone | Trips voided by an admin. |
| `by_currency[].gross_amount_minor` | number | minor currency units | everyone | Sum of trip totals before fees, including tips. |
| `by_currency[].tip_amount_minor` | number | minor currency units | everyone | Tips included in gross. |
| `by_currency[].card_processing_fee_minor` | number | minor currency units | everyone | Card processing fees on Meter Pay payments. |
| `by_currency[].net_after_fees_minor` | number | minor currency units | everyone | Gross minus card processing fees. |
| `by_currency[].driver_earnings_minor` | number | minor currency units | everyone | Portion owed to drivers under the payout policy. |
| `by_currency[].fleet_cut_minor` | number | minor currency units | everyone | Portion retained by the fleet. |
| `by_currency[].collected_amount_minor` | number | minor currency units | everyone | Amount actually collected (any channel). |
| `by_currency[].digital_collected_minor` | number | minor currency units | everyone | Collected through Meter Pay (card). |
| `by_currency[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash by drivers. |
| `by_currency[].other_collected_minor` | number | minor currency units | everyone | Collected through other means (invoice, external terminal). |
| `by_currency[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value of trips not yet marked paid. |
| `by_currency[].fleet_owes_driver_minor` | number | minor currency units | everyone | Outstanding balance the fleet owes its drivers. |
| `by_currency[].driver_owes_fleet_minor` | number | minor currency units | everyone | Outstanding cash drivers still owe the fleet. |
| `by_currency[].distance_meters` | number | meters | everyone | Total metered distance. |
| `by_currency[].duration_seconds` | number | seconds | everyone | Total metered duration. |
| `trend` | array |  | everyone | Most recent 50 daily ledger currency buckets. Inspect trend_truncated; narrow the range or use query_metrics for complete aggregates. |
| `trend[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `trend[].trip_count` | number |  | everyone | Trips in this currency in the period. |
| `trend[].gross_amount_minor` | number | minor currency units | everyone | Sum of trip totals before fees, including tips. |
| `trend[].driver_earnings_minor` | number | minor currency units | everyone | Portion owed to drivers under the payout policy. |
| `trend[].fleet_cut_minor` | number | minor currency units | everyone | Portion retained by the fleet. |
| `trend[].collected_amount_minor` | number | minor currency units | everyone | Amount actually collected (any channel). |
| `trend[].digital_collected_minor` | number | minor currency units | everyone | Collected through Meter Pay (card). |
| `trend[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash by drivers. |
| `trend[].other_collected_minor` | number | minor currency units | everyone | Collected through other means (invoice, external terminal). |
| `trend[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value of trips not yet marked paid. |
| `trend[].card_processing_fee_minor` | number | minor currency units | everyone | Card processing fees on Meter Pay payments. |
| `trend[].distance_meters` | number | meters | everyone | Total metered distance. |
| `trend[].duration_seconds` | number | seconds | everyone | Total metered duration. |
| `trend[].bucket_start` | string |  | everyone | Start of the accounting time bucket (ISO 8601). |
| `trend_truncated` | boolean |  | everyone | Older trend buckets were omitted. Summary totals and balances still cover the full requested range. |
| `drivers` | array |  | everyone | Per-driver rollups. |
| `drivers[].member_id` | string |  | everyone | Opaque member id, or "unknown" for trips whose driver account was deleted. |
| `drivers[].display_name` | string\|null |  | everyone | Driver display name, or null. |
| `drivers[].pending_void_requests` | number |  | everyone | Void requests from this driver awaiting review. |
| `drivers[].by_currency` | array |  | everyone | Rollups per currency for this driver. |
| `drivers[].by_currency[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `drivers[].by_currency[].trip_count` | number |  | everyone | Trips in this currency in the period. |
| `drivers[].by_currency[].paid_trip_count` | number |  | everyone | Trips marked paid (any channel). |
| `drivers[].by_currency[].voided_trip_count` | number |  | everyone | Trips voided by an admin. |
| `drivers[].by_currency[].gross_amount_minor` | number | minor currency units | everyone | Sum of trip totals before fees, including tips. |
| `drivers[].by_currency[].tip_amount_minor` | number | minor currency units | everyone | Tips included in gross. |
| `drivers[].by_currency[].card_processing_fee_minor` | number | minor currency units | everyone | Card processing fees on Meter Pay payments. |
| `drivers[].by_currency[].net_after_fees_minor` | number | minor currency units | everyone | Gross minus card processing fees. |
| `drivers[].by_currency[].driver_earnings_minor` | number | minor currency units | everyone | Portion owed to drivers under the payout policy. |
| `drivers[].by_currency[].fleet_cut_minor` | number | minor currency units | everyone | Portion retained by the fleet. |
| `drivers[].by_currency[].collected_amount_minor` | number | minor currency units | everyone | Amount actually collected (any channel). |
| `drivers[].by_currency[].digital_collected_minor` | number | minor currency units | everyone | Collected through Meter Pay (card). |
| `drivers[].by_currency[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash by drivers. |
| `drivers[].by_currency[].other_collected_minor` | number | minor currency units | everyone | Collected through other means (invoice, external terminal). |
| `drivers[].by_currency[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value of trips not yet marked paid. |
| `drivers[].by_currency[].fleet_owes_driver_minor` | number | minor currency units | everyone | Outstanding balance the fleet owes its drivers. |
| `drivers[].by_currency[].driver_owes_fleet_minor` | number | minor currency units | everyone | Outstanding cash drivers still owe the fleet. |
| `drivers[].by_currency[].distance_meters` | number | meters | everyone | Total metered distance. |
| `drivers[].by_currency[].duration_seconds` | number | seconds | everyone | Total metered duration. |
| `queue_counts` | object\|null |  | everyone | Reconciliation queue counts, or null. |
| `queue_counts.unrecorded` | number |  | everyone | Trips with no payment recorded. |
| `queue_counts.cash` | number |  | everyone | Cash trips awaiting settlement. |
| `queue_counts.pending_void` | number |  | everyone | Void requests awaiting review. |
| `queue_counts.delete_eligible` | number |  | everyone | Trips eligible for deletion. |
## LedgerEntryPage

Result of list_ledger_entries: ledger rows, newest first, in the requested window.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].entry_id` | string |  | everyone | Stable ledger entry id, e.g. "charge:<trip id>" or "settlement:<settlement id>". |
| `items[].occurred_at` | string | ISO 8601 | everyone | When the entry was posted. |
| `items[].type` | enum |  | everyone | charge: trip fare; booking_charge: booking charge without a trip; cash_payment/meterpay_payment: money collected; driver_payout/fleet_payout: transfers; processing_fee: card fees; settlement: cash settled between driver and fleet; void_adjustment/payout_reversal: reversals after an approved void. Values: `charge`, `booking_charge`, `cash_payment`, `meterpay_payment`, `driver_payout`, `fleet_payout`, `processing_fee`, `settlement`, `void_adjustment`, `payout_reversal`. |
| `items[].amount_minor` | number | minor currency units | everyone | Signed amount. Negative values leave the fleet (payouts, fees, reversals, settlements paid to drivers). |
| `items[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `items[].status` | enum |  | everyone | pending while a void request on the trip awaits review. Values: `posted`, `pending`. |
| `items[].description` | string |  | everyone | Short English entry label. |
| `items[].member_id` | string\|null |  | everyone | Driver (member id) the entry belongs to, or null. |
| `items[].driver_name` | string\|null |  | everyone | Driver display name, or null. |
| `items[].trip_id` | string\|null |  | everyone | Trip behind the entry, or null. |
| `items[].booking_id` | string\|null |  | everyone | Booking behind the entry, or null. |
| `items[].settlement_id` | string\|null |  | everyone | Settlement behind the entry, or null. |
| `items[].void_request_id` | string\|null |  | everyone | Void request that produced or holds the entry, or null. |
| `items[].payment_method` | string\|null |  | everyone | Recorded payment method of the trip or booking, or null. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
