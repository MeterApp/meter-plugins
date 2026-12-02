# Meter tools reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../tools.md) for all definitions.

## create_customer

**Add a customer** · personas: `fleet_owner, fleet_admin, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `CustomerWrite`

Add a customer (rider) to a fleet's Customers list or a solo driver's own customers by phone number: finds the Meter rider with that number or creates one, links them to you and fills a missing first/last name. An email finds only a rider Meter already knows. Sends the customer nothing. Fleet owners/admins and solo drivers. Preview with dry_run: true, then confirm with proposal_id. Use the returned rider_id with create_booking or create_quote; import many at once with import_customers.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet to add the customer to (owners/admins). Omit as a solo driver. |
| `first_name` | string | no |  | Customer first name. |
| `last_name` | string | no |  | Customer last name. |
| `phone` | string | no |  | Customer mobile number, ideally E.164 (+15551234567). A national number is read in the fleet's country. |
| `email` | string (email) | no |  | Customer email. Only finds a rider Meter already knows; a new customer needs a phone number. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"create_customer","arguments":{"first_name":"Maria","last_name":"Garcia","phone":"+15551234567","dry_run":true}}
```
## update_customer

**Edit a customer's name** · personas: `fleet_owner, fleet_admin, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `CustomerWrite`

Set a customer's first and last name, as the console's Customers page allows: only while the rider's name is missing or incomplete. A name the rider already set is their own account name and stays locked (the result says so). Phone and email belong to the rider's account and cannot be changed. Fleet owners/admins and solo drivers, for their own customers. Preview with dry_run: true, then confirm with proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet the customer belongs to (owners/admins). Omit as a solo driver. |
| `rider_id` | string (uuid) | yes |  | Customer from list_customers. |
| `first_name` | string | yes |  | Customer first name. |
| `last_name` | string | yes |  | Customer last name. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"update_customer","arguments":{"rider_id":"55555555-5555-4555-8555-555555555555","first_name":"Maria","last_name":"Garcia","dry_run":true}}
```
## import_customers

**Import customers (bulk, CSV)** · personas: `fleet_owner, fleet_admin, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `CustomerImportWrite`

Bulk-add customers to a fleet or a solo driver's customer list from a list or CSV text (columns name, first_name, last_name, phone, email), up to 200 rows per call. dry_run: true reports every row: create (new rider), add_existing, update_name (fills a missing name), unchanged, duplicate (same phone/email earlier in the file) and invalid rows with the reason; confirming with proposal_id writes them. Idempotent: rows are matched by normalized phone or email, so re-importing the same file changes nothing. Customers are not messaged or subscribed to anything. Fleet owners/admins and solo drivers.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet to import into (owners/admins). Omit as a solo driver. |
| `customers` | array of object | no |  | Up to 200 customers. Use this or csv. |
| `csv` | string | no |  | CSV text with a header row naming columns name, first_name, last_name, phone and/or email (other columns are ignored); up to 200 data rows. |
| `default_country` | string | no |  | ISO country (e.g. US) for phone numbers written without a + country code; defaults to the fleet's country. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"import_customers","arguments":{"csv":"name,phone,email\nMaria Garcia,+15551234567,maria@example.com","dry_run":true}}
```
## request_trip_void

**Request a trip void** · personas: `fleet_owner, fleet_admin, fleet_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripVoidRequestWrite`

Ask the fleet to void a trip (wrong fare, duplicate, cash entry error, dispute), as Request void in the app and console does. The trip's driver or a fleet owner/admin; an owner/admin then approves or rejects it in the Meter console. A trip with a pending request returns that request. Preview with dry_run: true, then confirm the saved proposal_id with identical arguments. Nothing is refunded until the request is approved.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from list_trips or get_trip. |
| `reason` | string | yes |  | Why the trip should be voided, shown to the reviewer. |
| `reason_code` | "driver_request" \| "fleet_admin_request" \| "cash_entry_error" \| "fare_error" \| "duplicate_trip" \| "rider_dispute" \| "other" | no |  | Category of the request for the trip audit log. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"request_trip_void","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","reason":"Duplicate of the trip recorded a minute earlier.","reason_code":"duplicate_trip","dry_run":true}}
```
## update_trip_note

**Set a trip's internal note** · personas: `fleet_owner, fleet_admin, fleet_driver, solo_driver` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripNoteWrite`

Write or clear a trip's private internal note, which only the trip's driver and fleet owners/admins see (never the rider). The trip's driver or a fleet owner/admin. Preview with dry_run: true showing the old and new note, then confirm the saved proposal_id with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from list_trips or get_trip. |
| `internal_note` | string \| null | yes |  | Private note for the driver and fleet owners/admins; null or empty clears it. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"update_trip_note","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","internal_note":"Rider paid the tolls in cash.","dry_run":true}}
```
## send_quote

**Send a quote** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteActionWrite`

Use dry_run for the exact revision and expiry, then confirm with proposal_id for one rider notification decision. Queued or completed processing does not prove delivery; unknown attempts require manual handoff. One send or reminder per quote per hour.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Current owned quote identifier. |
| `expires_at` | string (date-time) | yes |  | Exact confirmation deadline approved in the preview; a changed pickup window refuses instead of shortening it silently. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"send_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","expires_at":"2026-10-05T12:00:00.000Z","dry_run":true}}
```
## extend_quote

**Extend quote expiry** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteActionWrite`

Use dry_run then proposal_id to confirm the exact absolute expiry within the current native pickup/cutoff window. Does not notify, charge, book or alter its priced revision.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Current owned quote identifier. |
| `expires_at` | string (date-time) | yes |  | Exact desired confirmation deadline, within the current native pickup/cutoff window. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"extend_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","expires_at":"2026-10-05T12:00:00.000Z","dry_run":true}}
```
## withdraw_quote

**Withdraw a quote** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteActionWrite`

Use dry_run to preview withdrawal of an open quote and a queued rider notification, then confirm with proposal_id. Does not cancel a booking, charge or refund. Unknown notification attempts require manual handoff.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Current owned open quote identifier. |
| `reason` | string \| null | no | `null` | Optional withdrawal reason retained in native audit. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"withdraw_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","dry_run":true}}
```
## follow_up_quote

**Remind a quote rider** · personas: `solo_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteActionWrite`

Use dry_run then proposal_id to confirm one reminder to the current quote rider. Does not request its owner to follow up. One send or reminder per quote per hour; unknown attempts are not automatically resent.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Current owned open quote identifier. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"follow_up_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","dry_run":true}}
```
## create_quote

**Create a draft quote** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteWrite`

Use dry_run: true to preview a priced route for an existing authorized rider, then confirm the identical saved proposal. Stores a draft quote and canonical estimate only. Does not send it, reserve availability, create a booking or charge. Fleet requests must select one priced ride option; changed route or pricing sources require a fresh preview.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet ID. Set exactly one of fleet_id or fare_id. |
| `fare_id` | string (uuid) | no |  | Your own personal fare ID; private fares of other drivers are unavailable. |
| `ride_option_id` | string (uuid) | no |  | Optional ride option belonging to the selected fleet. |
| `service_type` | "POINT_TO_POINT" \| "METERED" \| "TIME" | no | `"POINT_TO_POINT"` | Ride product. Personal fares support point-to-point only. |
| `origin` | object | yes |  | Pickup coordinates. |
| `destination` | object | no |  | Drop-off coordinates; required for point-to-point, optional for TIME. |
| `waypoints` | array of object | no |  | Up to ten intermediate stops, in travel order. |
| `start_timestamp` | string (date-time) | no |  | Scheduled pickup with timezone, at least one minute in the future; omit for ASAP. |
| `duration_minutes` | integer | no |  | TIME booking duration in minutes, matching fleet slot and minimum rules. |
| `passenger_count` | integer | no | `1` | Requested passengers; fleet estimate-v2 falls back to one above its maximum capacity. |
| `enable_payment_method_scoped_card_fees` | boolean | no | `false` | Match estimate-v2 opt-in: keep cash as active total and expose a separate card variant. Personal fares use their existing payment policy. |
| `rider_id` | string (uuid) | yes |  | Existing rider in your customers or the current admin-managed fleet. No contact import. |
| `validity_minutes` | integer \| null | no | `null` | Requested validity in minutes; native ASAP, scheduled pickup and cancellation deadlines may shorten it. Null uses the native default. |
| `notes` | string \| null | no | `null` | Optional internal quote notes. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"create_quote","arguments":{"fare_id":"11111111-1111-4111-8111-111111111111","rider_id":"22222222-2222-4222-8222-222222222222","origin":{"latitude":40.7,"longitude":-74},"destination":{"latitude":40.8,"longitude":-74},"dry_run":true}}
```
## price_quote

**Set a quote price** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteWrite`

Use dry_run: true to preview the exact custom total and reason on a current draft or open quote, then confirm its saved proposal. Null removes the override and restores the stored estimate. Fleet drivers require current override permission and their own authored or preferred-driver quote. Does not send, charge, refund or book.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Current draft or open quote to price. |
| `currency_code` | string | yes |  | Exact supported currency of the stored quote. |
| `total_unit_amount` | integer \| null | yes |  | Exact total in currency minor units, or null to remove the custom override and restore the captured estimate. |
| `reason` | string \| null | no | `null` | Optional pricing reason; clearing the override also clears its reason. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"price_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","currency_code":"KWD","total_unit_amount":1234,"dry_run":true}}
```
## list_quotes

**List quotes** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `QuotePage`

Read bounded currently authorized stored quote facts. Does not create estimates, contact riders, reserve bookings, or query payment providers.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "me" \| "fleet" \| "rider" | no | `"me"` | Individually owned quotes, selected fleet quotes, or quotes attached to the caller as rider. Fleet drivers see only their authored or preferred-driver quotes. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `status` | array of "draft" \| "open" \| "converted" \| "declined" \| "expired" \| "withdrawn" | no |  | Stored lifecycle statuses to include; omitted includes all statuses. |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"list_quotes","arguments":{"scope":"me","limit":50}}
```
## get_quote

**Get quote** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `QuoteDetail`

Read one currently authorized stored quote summary. Stored prices and lifecycle timestamps are facts; they do not prove delivery or payment acceptance.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "me" \| "fleet" \| "rider" | no | `"me"` | Individually owned quotes, selected fleet quotes, or quotes attached to the caller as rider. Fleet drivers see only their authored or preferred-driver quotes. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `quote_id` | string (uuid) | yes |  | Quote identifier from list_quotes. |

Example:

```json
{"name":"get_quote","arguments":{"scope":"me","quote_id":"11111111-1111-4111-8111-111111111111"}}
```
## add_trip_fee

**Add a trip fee** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripAdjustmentWrite`

Add a fee to an unpaid ordinary trip and recalculate its receipt atomically. Driver own trips or fleet admins. Bookings, invoices and provider-linked or uncertain payments require a human handoff. Preview first. Show dry_run: true preview, then repeat the exact proposal_id with dry_run: false only after explicit confirmation.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from get_trip or list_trips. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `amount_minor` | integer | yes |  | Fee in smallest currency units; for KWD, 125 minor units = 0.125 KWD. |
| `currency` | string | yes |  | Exact trip currency from get_trip.currency. |
| `memo` | string | yes |  |  |
| `taxable` | boolean | yes |  |  |
| `is_tip` | boolean | no | `false` |  |

Example:

```json
{"name":"add_trip_fee","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","dry_run":true,"amount_minor":125,"currency":"KWD","memo":"Toll","taxable":false}}
```
## remove_trip_fee

**Remove a trip fee** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripAdjustmentWrite`

Remove an exact saved fee from an unpaid ordinary trip and recalculate its receipt atomically. Driver own trips or fleet admins. Preview first; payment coordination contexts require a human handoff. Show dry_run: true preview, then repeat the exact proposal_id with dry_run: false only after explicit confirmation.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from get_trip or list_trips. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `fee_id` | string | yes |  | Exact saved fee id; do not invent an id. |

Example:

```json
{"name":"remove_trip_fee","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","dry_run":true,"fee_id":"saved-fee-id"}}
```
## add_trip_discount

**Add a trip discount** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripAdjustmentWrite`

Add a fixed minor-unit or percentage discount to an unpaid ordinary trip and recalculate its receipt atomically. Driver own trips or fleet admins. Preview first; payment coordination contexts require a human handoff. Show dry_run: true preview, then repeat the exact proposal_id with dry_run: false only after explicit confirmation.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from get_trip or list_trips. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `discount` | any | yes |  |  |
| `reason` | string | no |  |  |

Example:

```json
{"name":"add_trip_discount","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","dry_run":true,"discount":{"type":"percentage","percentage":10}}}
```
## remove_trip_discount

**Remove a trip discount** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripAdjustmentWrite`

Remove an exact saved discount from an unpaid ordinary trip and recalculate its receipt atomically. Driver own trips or fleet admins. Preview first; payment coordination contexts require a human handoff. Show dry_run: true preview, then repeat the exact proposal_id with dry_run: false only after explicit confirmation.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from get_trip or list_trips. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `discount_id` | string | yes |  | Exact saved discount id; do not invent an id. |

Example:

```json
{"name":"remove_trip_discount","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","dry_run":true,"discount_id":"saved-discount-id"}}
```
## mark_trip_cash_paid

**Record cash payment** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `TripAdjustmentWrite`

Record a confirmed unpaid ordinary trip as cash paid. Current fleet owners or admins only. Read get_trip.cash_total_minor; a missing cash amount requires Meter. Bookkeeping only; this never collects, refunds or transfers money. Preview the exact cash total first. Provider, invoice, booking or uncertain-payment contexts require a human handoff. Show dry_run: true preview, then repeat the exact proposal_id with dry_run: false only after explicit confirmation.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string (uuid) | yes |  | Trip id from get_trip or list_trips. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `amount_minor` | integer | yes |  | Exact get_trip.cash_total_minor confirmed by the user, in smallest currency units. Never substitute the active total or infer a missing cash amount. |
| `currency` | string | yes |  | Exact trip currency from get_trip.currency. |
| `note` | string | no |  |  |

Example:

```json
{"name":"mark_trip_cash_paid","arguments":{"trip_id":"22222222-2222-4222-8222-222222222222","dry_run":true,"amount_minor":125,"currency":"KWD"}}
```
## list_trips

**List metered trips** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `TripPage`

List completed metered trips, newest first, with times, distance, pickup and drop-off addresses, fare name, receipt total and tip, payment method and paid status. Drivers get only their own trips (driver="me"). Owners and admins may use driver="all" for every driver in the fleet or a member_id from list_fleet_members. Filter by start_date/end_date; page with cursor and limit (max 100). search_trips sorts and filters. Trips are metered rides, not bookings: use list_bookings for scheduled rides that have not happened yet. No GPS traces are returned.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `driver` | string | no | `"me"` | "me" (default) for the caller's own trips, "all" for every driver in the fleet (owners/admins only), or a member id from list_fleet_members (owners/admins only). |
| `start_date` | string | no |  | Only trips that started at or after this time (ISO 8601). |
| `end_date` | string | no |  | Only trips that started at or before this time (ISO 8601). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"list_trips","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","driver":"all","start_date":"2026-09-01","limit":25}}
```
## search_trips

**Sort and filter trips** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `TripPage`

list_trips with sorting and filters: sort by start time, fare (total_minor) or distance, and filter by paid/unpaid/void state, payment_method, min/max_total_minor, currency, customer (rider_id), booking_id, has_tip and text search over places, fare name and note. Same people, scopes (driver="me", "all" or a member_id) and Trip fields as list_trips. Reads at most 1,000 trips of the start_date/end_date window, or of the booking or customer, and returns invalid_argument above that: narrow the dates. Page with cursor, repeating the same sort and filters. Use export_data dataset="trips" for a CSV of a whole window.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `driver` | string | no | `"me"` | "me" (default) for the caller's own trips, "all" for every driver in the fleet (owners/admins only), or a member id from list_fleet_members (owners/admins only). |
| `start_date` | string | no |  | Only trips that started at or after this time (ISO 8601). |
| `end_date` | string | no |  | Only trips that started at or before this time (ISO 8601). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `sort` | "start_time_desc" \| "start_time_asc" \| "fare_desc" \| "fare_asc" \| "distance_desc" \| "distance_asc" | no |  | start_time_desc (default), start_time_asc, fare_desc, fare_asc, distance_desc or distance_asc. Fare sorts by total_minor without currency conversion; trips without a value come last. |
| `status` | array of "paid" \| "unpaid" \| "void_requested" \| "voided" | no |  | Only trips in any of these payment or void states. |
| `payment_method` | array of "cash" \| "terminal" \| "web_link" \| "web_link_prepaid" \| "square_app" \| "other" \| "none" | no |  | Only these recorded payment methods; "none" matches trips with no method recorded. |
| `min_total_minor` | integer | no |  | Only trips whose receipt total is at least this (minor units). |
| `max_total_minor` | integer | no |  | Only trips whose receipt total is at most this (minor units). |
| `currency` | string | no |  | Only trips in this currency (ISO 4217). |
| `rider_id` | string (uuid) | no |  | Only trips for this customer (rider_id from list_customers), through the booking or a manual rider link. Needs no date window. |
| `booking_id` | string (uuid) | no |  | Only the trip that fulfilled this booking. Needs no date window. |
| `has_tip` | boolean | no |  | true: only tipped trips; false: only trips without a tip. |
| `search` | string | no |  | Case-insensitive text matched against pickup and drop-off names and addresses, the fare name and the trip note. |

Example:

```json
{"name":"search_trips","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","driver":"all","start_date":"2026-09-01","end_date":"2026-09-30T23:59:59Z","sort":"fare_desc","status":["unpaid"],"limit":25}}
```
