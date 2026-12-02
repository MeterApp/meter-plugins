# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## DriverBalancePage

Result of list_driver_balances: per-driver balances and collections per currency for the window.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].member_id` | string |  | everyone | Opaque member id, or "unknown" for trips whose driver account was deleted. |
| `items[].display_name` | string\|null |  | everyone | Driver display name, or null. |
| `items[].pending_void_requests` | number |  | everyone | Void requests from this driver awaiting review. |
| `items[].by_currency` | array |  | everyone | Rollups per currency for this driver. |
| `items[].by_currency[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `items[].by_currency[].trip_count` | number |  | everyone | Trips in this currency in the period. |
| `items[].by_currency[].paid_trip_count` | number |  | everyone | Trips marked paid (any channel). |
| `items[].by_currency[].voided_trip_count` | number |  | everyone | Trips voided by an admin. |
| `items[].by_currency[].gross_amount_minor` | number | minor currency units | everyone | Sum of trip totals before fees, including tips. |
| `items[].by_currency[].tip_amount_minor` | number | minor currency units | everyone | Tips included in gross. |
| `items[].by_currency[].card_processing_fee_minor` | number | minor currency units | everyone | Card processing fees on Meter Pay payments. |
| `items[].by_currency[].net_after_fees_minor` | number | minor currency units | everyone | Gross minus card processing fees. |
| `items[].by_currency[].driver_earnings_minor` | number | minor currency units | everyone | Portion owed to drivers under the payout policy. |
| `items[].by_currency[].fleet_cut_minor` | number | minor currency units | everyone | Portion retained by the fleet. |
| `items[].by_currency[].collected_amount_minor` | number | minor currency units | everyone | Amount actually collected (any channel). |
| `items[].by_currency[].digital_collected_minor` | number | minor currency units | everyone | Collected through Meter Pay (card). |
| `items[].by_currency[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash by drivers. |
| `items[].by_currency[].other_collected_minor` | number | minor currency units | everyone | Collected through other means (invoice, external terminal). |
| `items[].by_currency[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value of trips not yet marked paid. |
| `items[].by_currency[].fleet_owes_driver_minor` | number | minor currency units | everyone | Outstanding balance the fleet owes its drivers. |
| `items[].by_currency[].driver_owes_fleet_minor` | number | minor currency units | everyone | Outstanding cash drivers still owe the fleet. |
| `items[].by_currency[].distance_meters` | number | meters | everyone | Total metered distance. |
| `items[].by_currency[].duration_seconds` | number | seconds | everyone | Total metered duration. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## SettlementPage

Result of list_settlements: newest first.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].settlement_id` | string |  | everyone | Settlement id. |
| `items[].member_id` | string |  | everyone | Driver (member id) who settled. |
| `items[].driver_name` | string\|null |  | everyone | Driver display name, or null. |
| `items[].direction` | enum |  | everyone | driver_to_fleet: the driver handed cash to the fleet; fleet_to_driver: the fleet paid the driver. Values: `driver_to_fleet`, `fleet_to_driver`. |
| `items[].source` | string |  | everyone | How the settlement was recorded (manual, payout offset, ...). |
| `items[].amount_minor` | number | minor currency units | everyone | Settled amount (positive). |
| `items[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `items[].settled_at` | string | ISO 8601 | everyone | When the money changed hands. |
| `items[].recorded_at` | string | ISO 8601 | everyone | When it was recorded in Meter. |
| `items[].trip_count` | number |  | everyone | Trips this settlement covers. |
| `items[].trips` | array |  | everyone | Up to 100 covered trips; trip_count has the full count. |
| `items[].trips[].trip_id` | string |  | everyone | Covered trip. |
| `items[].trips[].applied_amount_minor` | number | minor currency units | everyone | Part of the settlement applied to this trip. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## AccountingExceptionPage

Result of list_accounting_exceptions.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].exception_id` | string |  | everyone | Stable exception id. |
| `items[].code` | enum |  | everyone | missing_payment_method: paid without a method; uncaptured_payment: card authorized but not captured; refunded_payment: refunded after collection; payout_not_delivered: a payout did not arrive; recovered_trip: rebuilt from settlement evidence; settled_void: a settled trip was later voided; unavailable_settled_trip: a settled trip is no longer readable. Values: `missing_payment_method`, `uncaptured_payment`, `refunded_payment`, `payout_not_delivered`, `recovered_trip`, `settled_void`, `unavailable_settled_trip`. |
| `items[].trip_id` | string |  | everyone | Trip with the evidence mismatch. |
| `items[].member_id` | string\|null |  | everyone | Driver (member id), or null. |
| `items[].driver_name` | string\|null |  | everyone | Driver display name, or null. |
| `items[].amount_minor` | number | minor currency units | everyone | Amount at stake. |
| `items[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `items[].occurred_at` | string | ISO 8601 | everyone | When the trip happened. |
| `items[].settlement_ids` | array |  | everyone | Settlements linked to the trip. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## DriverAccounting

Result of get_driver_accounting: one driver's balance, trips and settlements.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string\|null |  | everyone | The fleet, or null for a driver's own all-fleet view. |
| `start_date` | string\|null | ISO 8601 | everyone | Inclusive period start, or null for all time. |
| `end_date` | string\|null | ISO 8601 | everyone | Exclusive period end. |
| `driver` | object |  | everyone | Balance rollup. |
| `driver.member_id` | string |  | everyone | Opaque member id, or "unknown" for trips whose driver account was deleted. |
| `driver.display_name` | string\|null |  | everyone | Driver display name, or null. |
| `driver.pending_void_requests` | number |  | everyone | Void requests from this driver awaiting review. |
| `driver.by_currency` | array |  | everyone | Rollups per currency for this driver. |
| `driver.by_currency[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `driver.by_currency[].trip_count` | number |  | everyone | Trips in this currency in the period. |
| `driver.by_currency[].paid_trip_count` | number |  | everyone | Trips marked paid (any channel). |
| `driver.by_currency[].voided_trip_count` | number |  | everyone | Trips voided by an admin. |
| `driver.by_currency[].gross_amount_minor` | number | minor currency units | everyone | Sum of trip totals before fees, including tips. |
| `driver.by_currency[].tip_amount_minor` | number | minor currency units | everyone | Tips included in gross. |
| `driver.by_currency[].card_processing_fee_minor` | number | minor currency units | everyone | Card processing fees on Meter Pay payments. |
| `driver.by_currency[].net_after_fees_minor` | number | minor currency units | everyone | Gross minus card processing fees. |
| `driver.by_currency[].driver_earnings_minor` | number | minor currency units | everyone | Portion owed to drivers under the payout policy. |
| `driver.by_currency[].fleet_cut_minor` | number | minor currency units | everyone | Portion retained by the fleet. |
| `driver.by_currency[].collected_amount_minor` | number | minor currency units | everyone | Amount actually collected (any channel). |
| `driver.by_currency[].digital_collected_minor` | number | minor currency units | everyone | Collected through Meter Pay (card). |
| `driver.by_currency[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash by drivers. |
| `driver.by_currency[].other_collected_minor` | number | minor currency units | everyone | Collected through other means (invoice, external terminal). |
| `driver.by_currency[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value of trips not yet marked paid. |
| `driver.by_currency[].fleet_owes_driver_minor` | number | minor currency units | everyone | Outstanding balance the fleet owes its drivers. |
| `driver.by_currency[].driver_owes_fleet_minor` | number | minor currency units | everyone | Outstanding cash drivers still owe the fleet. |
| `driver.by_currency[].distance_meters` | number | meters | everyone | Total metered distance. |
| `driver.by_currency[].duration_seconds` | number | seconds | everyone | Total metered duration. |
| `by_currency` | array |  | everyone | Totals per currency for this driver and period. |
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
| `trips` | object |  | everyone | Page of this driver's trips, newest first. Send trips.next_cursor as cursor. |
| `trips.items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `trips.items[].trip_id` | string |  | everyone | Trip id (use get_trip for details). |
| `trips.items[].occurred_at` | string | ISO 8601 | everyone | When the trip happened. |
| `trips.items[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `trips.items[].payment_method` | string\|null |  | everyone | Recorded payment method. |
| `trips.items[].payment_status` | string |  | everyone | paid_digital, paid_cash, paid_other or not_marked_paid. |
| `trips.items[].void_review_status` | string |  | everyone | none, pending, approved or rejected. |
| `trips.items[].is_voided` | boolean |  | everyone | Voided by an admin. |
| `trips.items[].gross_amount_minor` | number | minor currency units | everyone | Trip total incl. tip. |
| `trips.items[].tip_amount_minor` | number | minor currency units | everyone | Tip. |
| `trips.items[].card_processing_fee_minor` | number | minor currency units | everyone | Card fees. |
| `trips.items[].driver_earnings_minor` | number | minor currency units | everyone | Driver share. |
| `trips.items[].fleet_cut_minor` | number | minor currency units | everyone | Fleet share. |
| `trips.items[].collected_amount_minor` | number | minor currency units | everyone | Collected, any channel. |
| `trips.items[].cash_collected_minor` | number | minor currency units | everyone | Collected in cash. |
| `trips.items[].not_marked_paid_amount_minor` | number | minor currency units | everyone | Value not yet marked paid. |
| `trips.items[].driver_balance_delta_minor` | number |  | everyone | Change to the driver's balance with the fleet from this trip (positive: fleet owes driver). |
| `trips.items[].distance_meters` | number | meters | everyone | Metered distance. |
| `trips.items[].duration_seconds` | number | seconds | everyone | Metered duration. |
| `trips.next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `trips.has_more` | boolean |  | everyone | True when another page exists. |
| `settlements` | array\|null |  | everyone | Most recent 50 settlements in the period (fleet view only), or null. |
| `settlements[].settlement_id` | string |  | everyone | Settlement id. |
| `settlements[].member_id` | string |  | everyone | Driver (member id) who settled. |
| `settlements[].driver_name` | string\|null |  | everyone | Driver display name, or null. |
| `settlements[].direction` | enum |  | everyone | driver_to_fleet: the driver handed cash to the fleet; fleet_to_driver: the fleet paid the driver. Values: `driver_to_fleet`, `fleet_to_driver`. |
| `settlements[].source` | string |  | everyone | How the settlement was recorded (manual, payout offset, ...). |
| `settlements[].amount_minor` | number | minor currency units | everyone | Settled amount (positive). |
| `settlements[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `settlements[].settled_at` | string | ISO 8601 | everyone | When the money changed hands. |
| `settlements[].recorded_at` | string | ISO 8601 | everyone | When it was recorded in Meter. |
| `settlements[].trip_count` | number |  | everyone | Trips this settlement covers. |
| `settlements[].trips` | array |  | everyone | Up to 100 covered trips; trip_count has the full count. |
| `settlements[].trips[].trip_id` | string |  | everyone | Covered trip. |
| `settlements[].trips[].applied_amount_minor` | number | minor currency units | everyone | Part of the settlement applied to this trip. |
## DataExport

Result of export_data: one chunk of a dataset rendered from the authorized list tools. Money columns have *_minor integers plus a decimal string column; timestamps are ISO 8601 in the fleet timezone.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `dataset` | enum |  | everyone | Exported dataset. Values: `trips`, `bookings`, `customers`, `members`, `vehicles`, `ledger`, `settlements`, `trip_invoices`, `quotes`. |
| `filename` | string |  | everyone | Suggested file name. |
| `format` | enum |  | everyone | Format of data. Values: `csv`, `json`. |
| `timezone` | string |  | everyone | IANA timezone the timestamp columns are rendered in. |
| `row_count` | number |  | everyone | Rows in this chunk. |
| `columns` | array |  | everyone | Column names. |
| `data` | string\|array |  | everyone | CSV text (format csv, header row first) or row objects (format json). |
| `truncated` | boolean |  | everyone | More rows exist; call again with cursor=next_cursor and append. |
| `next_cursor` | string\|null |  | everyone | Cursor for the next chunk, or null when complete. |
## FleetSettings

Editable public and operational settings of a fleet (owners/admins). Never contains join codes, payout or payment-provider data.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Opaque fleet id. |
| `name` | string\|null |  | everyone | Fleet display name shown to riders. |
| `description` | string\|null |  | everyone | Public description (bio) shown on the booking page. |
| `contact_phone` | string\|null |  | everyone | Public contact phone riders can call. |
| `contact_whatsapp` | string\|null |  | everyone | Public WhatsApp number, or null. |
| `dispatch_phone` | string\|null |  | everyone | Phone number the dispatch desk answers, or null. |
| `website` | string\|null |  | everyone | Public website URL, or null. |
| `city` | string\|null |  | everyone | Primary city the fleet operates in. |
| `country_iso_code` | string\|null |  | everyone | ISO 3166-1 alpha-2 country code. |
| `region_iso_code` | string\|null |  | everyone | ISO 3166-2 region/state code, or null. |
| `currency_iso_code` | string\|null |  | everyone | ISO 4217 currency the fleet prices in. |
| `timezone` | string\|null |  | everyone | IANA timezone of the fleet. |
| `primary_color` | string\|null |  | everyone | Brand primary color as a hex string (e.g. "#1E90FF"), or null. |
| `secondary_color` | string\|null |  | everyone | Brand secondary color as a hex string, or null. |
| `show_driver_locations` | boolean |  | everyone | Whether riders see live driver locations on the public booking page. |
| `allow_fleet_custom_fares` | boolean |  | everyone | Whether drivers may run the meter with their own custom fares. |
| `allow_outside_origin_pickup` | boolean |  | everyone | Whether riders may request pickups outside the service zones. |
| `allow_outside_destination_dropoff` | boolean |  | everyone | Whether riders may request drop-offs outside the service zones. |
## FleetSettingsWrite

Result of update_fleet_settings: what changed and the fleet settings after the call.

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
| `fleet` | object |  | everyone | Editable public and operational settings of a fleet (owners/admins). Never contains join codes, payout or payment-provider data. |
| `fleet.fleet_id` | string |  | everyone | Opaque fleet id. |
| `fleet.name` | string\|null |  | everyone | Fleet display name shown to riders. |
| `fleet.description` | string\|null |  | everyone | Public description (bio) shown on the booking page. |
| `fleet.contact_phone` | string\|null |  | everyone | Public contact phone riders can call. |
| `fleet.contact_whatsapp` | string\|null |  | everyone | Public WhatsApp number, or null. |
| `fleet.dispatch_phone` | string\|null |  | everyone | Phone number the dispatch desk answers, or null. |
| `fleet.website` | string\|null |  | everyone | Public website URL, or null. |
| `fleet.city` | string\|null |  | everyone | Primary city the fleet operates in. |
| `fleet.country_iso_code` | string\|null |  | everyone | ISO 3166-1 alpha-2 country code. |
| `fleet.region_iso_code` | string\|null |  | everyone | ISO 3166-2 region/state code, or null. |
| `fleet.currency_iso_code` | string\|null |  | everyone | ISO 4217 currency the fleet prices in. |
| `fleet.timezone` | string\|null |  | everyone | IANA timezone of the fleet. |
| `fleet.primary_color` | string\|null |  | everyone | Brand primary color as a hex string (e.g. "#1E90FF"), or null. |
| `fleet.secondary_color` | string\|null |  | everyone | Brand secondary color as a hex string, or null. |
| `fleet.show_driver_locations` | boolean |  | everyone | Whether riders see live driver locations on the public booking page. |
| `fleet.allow_fleet_custom_fares` | boolean |  | everyone | Whether drivers may run the meter with their own custom fares. |
| `fleet.allow_outside_origin_pickup` | boolean |  | everyone | Whether riders may request pickups outside the service zones. |
| `fleet.allow_outside_destination_dropoff` | boolean |  | everyone | Whether riders may request drop-offs outside the service zones. |
## BookingSettings

Booking policy of a fleet (owners/admins): dispatch, payment, lead time, cancellation terms.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | The fleet these settings belong to. |
| `availability` | array (optional) |  | everyone | Weekly booking hours in fleet timezone. Overnight windows are supported; omitted days normalize to open all day. Absent only in replayed results saved before availability was exposed. |
| `availability[].day` | enum |  | everyone | Day of the week in fleet timezone. Values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`. |
| `availability[].enabled` | boolean |  | everyone | Whether riders may book on this day. |
| `availability[].start_time` | string |  | everyone | Opening time, HH:mm in fleet timezone. |
| `availability[].end_time` | string |  | everyone | Closing time, HH:mm. Earlier than opening means overnight. |
| `dispatch_mode` | enum |  | everyone | How new bookings reach drivers: NONE (dispatcher assigns manually), ALL_ONLINE_DRIVERS (offered to every online driver), AUTO_DISPATCH (nearest available driver). Values: `NONE`, `ALL_ONLINE_DRIVERS`, `AUTO_DISPATCH`. |
| `payment_mode` | enum |  | everyone | pre_payment_required: riders add a card when they book; it is authorized before pickup and charged the final fare after the trip. payments_optional: no card at booking; riders pay the driver after the trip (cash, Tap to Pay, payment link) or online from their trip receipt. disabled: deprecated; merged into payments_optional and no longer stored. Values: `disabled`, `payments_optional`, `pre_payment_required`. |
| `min_lead_time_seconds` | number | seconds | everyone | Minimum notice between booking and pickup. |
| `time_slot_minutes` | number\|null | minutes | everyone | Granularity of hourly (time) bookings, or null when not set. |
| `minimum_duration_minutes` | number\|null | minutes | everyone | Minimum length of an hourly booking, or null. |
| `cancellation_fee_fraction` | number |  | everyone | Rider cancellation fee as a fraction of the fare (0-1) once the grace period has passed. |
| `cancellation_fee_minimum_unit_amount` | number | minor currency units | everyone | Minimum rider cancellation fee in the fleet currency's minor unit. |
| `cancellation_grace_period_seconds` | number | seconds | everyone | How long after booking a rider may cancel for free. |
| `driver_cancellation_allowed_reasons` | array |  | everyone | Reasons a driver may pick when cancelling an accepted booking. |
| `driver_cancellation_fee_mode` | enum |  | everyone | What happens to the cancellation fee when a driver cancels. Values: `none`, `standard_cancellation_fee`, `support_review`. |
| `driver_no_show_grace_period_seconds` | number | seconds | everyone | How long a driver waits at pickup before reporting a no-show. |
| `driver_post_pickup_cancellation_mode` | enum |  | everyone | Whether drivers may cancel after pickup and whether support must approve. Values: `disabled`, `driver_cancel`, `support_approval`. |
| `owner_booking_email_enabled` | boolean |  | everyone | Whether the fleet owner is emailed about each new booking. |
| `individual_passenger_capacity` | number |  | everyone | Default passenger capacity for bookings without a ride option. |
| `updated_at` | string\|null | ISO 8601 | everyone | When the settings last changed. |
