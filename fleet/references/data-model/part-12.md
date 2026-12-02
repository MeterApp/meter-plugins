# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## PlanCatalog

Meter plans with current prices, purchase channels and the capabilities each unlocks. Read-only; subscribing happens in Meter through get_action_link.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `currency` | string\|null |  | everyone | Requested display currency (ISO 4217, upper-case), or null for the catalog's base currency. |
| `plans` | array |  | everyone | Every Meter plan, from free to Fleet. |
| `plans[].plan` | enum |  | everyone | Plan code, as reported by get_subscription. Values: `free`, `meter_pro`, `meter_fleet`. |
| `plans[].name` | string |  | everyone | Plan name. |
| `plans[].includes` | array |  | everyone | Lower plans whose capabilities this plan also unlocks. |
| `plans[].purchase_channels` | array |  | everyone | Where the plan can be bought. Empty for the free plan. |
| `plans[].subscribe_action` | enum\|null |  | everyone | get_action_link action that starts this plan, or null for the free plan. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `plans[].price_source` | enum |  | everyone | meter_catalog: prices below are Meter's web prices. store: the App Store or Google Play sets the price for the buyer's region; it is shown in the Meter app before purchase. Values: `free`, `meter_catalog`, `store`. |
| `plans[].prices` | array |  | everyone | Current prices. Empty for free and store-priced plans. |
| `plans[].prices[].interval` | enum |  | everyone | Billing interval. Values: `day`, `week`, `month`, `year`. |
| `plans[].prices[].interval_count` | number |  | everyone | Number of intervals per billing period. |
| `plans[].prices[].amount_minor` | number | minor currency units | everyone | Amount in the currency's minor unit (cents for USD/EUR, yen for JPY). Divide by 100 for most currencies. |
| `plans[].prices[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `plans[].prices[].formatted` | string |  | everyone | The amount formatted for display in the caller's language. |
| `plans[].prices[].requested_currency_available` | boolean |  | everyone | False when the requested currency is not offered and the base currency is shown instead. |
| `plans[].prices[].trial_days` | number\|null |  | everyone | Free trial length offered with this price, or null. |
| `plans[].prices[].billing_model` | enum |  | everyone | flat: one fixed price per interval. per_active_driver: billed for each active driver in the period. store: priced and billed by the App Store or Google Play. Values: `flat`, `per_active_driver`, `store`. |
| `plans[].capabilities` | array |  | everyone | Capabilities this plan unlocks beyond the lower plans it includes, derived from Meter's entitlement policy. |
| `plans[].capabilities[].id` | string |  | everyone | Stable Meter capability ID, as used in entitlement decisions. |
| `plans[].capabilities[].scope` | enum |  | everyone | account: unlocked for the subscriber's own driving. fleet: unlocked for an active fleet's members, subject to each member's role. Values: `account`, `fleet`. |
| `plans[].capabilities[].description` | string |  | everyone | What the capability allows, from Meter's entitlement policy. |
| `plans[].unlimited_trips` | boolean |  | everyone | Whether the free trip allowance limit is lifted. |
| `checked_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
## ActionLink

Human continuation in Meter. Issuing a link never purchases, pays, refunds, or deletes anything.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `action` | enum |  | everyone | The human action requested. Values: `subscribe_pro`, `subscribe_fleet`, `manage_subscription`, `manage_store_subscription`, `change_plan`, `cancel_subscription`, `update_payment_method`, `meter_pay_setup`, `meter_pay_manage`, `respond_to_dispute`, `request_refund`, `upload_documents`, `edit_fleet_member`, `change_email`, `change_phone`, `delete_account`, `delete_fleet`, `upload_fleet_icon`, `draw_service_area`, `download_pay_stub`, `download_export`, `add_payment_method`, `finish_ride_payment`, `track_ride`, `review_quote`, `tip_ride`. |
| `label` | string |  | everyone | Localized action label; payment setup is called Meter Pay. |
| `url` | string |  | everyone | Meter page URL to present unchanged. Never a provider session or signed download URL. |
| `where_in_console` | string |  | everyone | Where the human can find the action in Meter. |
| `where_in_app` | string |  | everyone | Native app guidance, or instructions to open the web console. |
| `why_handoff` | string |  | everyone | Why the human must finish this action and whether it needs the store or Meter support. |
## ChangeRequest

An actor-owned change history entry. Never includes stored input, basis, result, or internal completion identifiers.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Proposal id. Confirmation still requires the original actor and channel. |
| `tool` | string |  | everyone | Tool that proposed this change. |
| `title` | string |  | everyone | Human-readable tool title. |
| `target_label` | string\|null |  | everyone | Display label of the affected object, or null after retention redaction. |
| `risk` | enum |  | everyone | Risk tier of the change. Values: `low`, `standard`, `sensitive`. |
| `status` | enum |  | everyone | Current proposal or application outcome. Values: `proposed`, `applying`, `applied`, `declined`, `expired`, `stale`, `failed`. |
| `changes` | array |  | everyone | Field changes; empty after retention redaction. |
| `changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `created_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `expires_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `decided_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `applied_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `redacted_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `error_code` | string\|null |  | everyone | Stable failure code, without internal error text. |
## ChangeRequestPage

A page of the signed-in actor’s assistant changes, with an opaque continuation cursor.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].id` | string |  | everyone | Proposal id. Confirmation still requires the original actor and channel. |
| `items[].tool` | string |  | everyone | Tool that proposed this change. |
| `items[].title` | string |  | everyone | Human-readable tool title. |
| `items[].target_label` | string\|null |  | everyone | Display label of the affected object, or null after retention redaction. |
| `items[].risk` | enum |  | everyone | Risk tier of the change. Values: `low`, `standard`, `sensitive`. |
| `items[].status` | enum |  | everyone | Current proposal or application outcome. Values: `proposed`, `applying`, `applied`, `declined`, `expired`, `stale`, `failed`. |
| `items[].changes` | array |  | everyone | Field changes; empty after retention redaction. |
| `items[].changes[].field` | string |  | everyone | Name of the changed argument, exactly as passed to the tool (e.g. "contact_phone", "fare.base"). |
| `items[].changes[].from` | string\|number\|boolean\|null\|array\|array |  | everyone | Value before the change. |
| `items[].changes[].to` | string\|number\|boolean\|null\|array\|array |  | everyone | Value after the change. |
| `items[].created_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `items[].expires_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `items[].decided_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `items[].applied_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `items[].redacted_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `items[].error_code` | string\|null |  | everyone | Stable failure code, without internal error text. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## Whoami

Result of `whoami`: who is calling and what they may read.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `profile` | object |  | everyone | The authenticated caller. |
| `profile.id` | string |  | everyone | Your profile id. Other tools refer to you by this id. |
| `profile.display_name` | string\|null |  | everyone | Your display name, or null if not set. |
| `profile.email` | string\|null |  | self | Your own email address (never shown for other users). |
| `profile.phone` | string\|null |  | self | Your own phone number in E.164 (never shown for other users). |
| `profile.created_at` | string\|null | ISO 8601 | everyone | When your Meter profile was created. |
| `fleets` | array |  | everyone | Every fleet you belong to. Empty for riders and solo drivers. |
| `fleets[].fleet_id` | string |  | everyone | Opaque fleet id. Send as `fleet_id` to fleet-scoped tools. |
| `fleets[].name` | string\|null |  | everyone | Fleet display name. |
| `fleets[].role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `fleets[].is_operational` | boolean |  | everyone | True when the fleet has finished onboarding and billing is active. Admin-only tools (members, accounting, fleet-wide trips) require an operational fleet. |
| `is_rider` | boolean |  | everyone | True when you have a rider account (you have booked rides). Rider-scoped tools return your own bookings. |
| `is_fleet_admin` | boolean |  | everyone | True when you are owner or admin of at least one fleet. |
| `default_fleet_id` | string\|null |  | everyone | When you belong to exactly one fleet, its id; fleet-scoped tools use it when `fleet_id` is omitted. Null otherwise. |
| `capabilities` | array |  | everyone | Human-readable summary of what you can read through this server, derived from your roles. |
| `connection` | object\|null (optional) |  | everyone | Verified OAuth app grant, or null for a first-party session. Manage or revoke the grant in Connected apps. |
| `connection.app_name` | string\|null |  | everyone | Stored OAuth app name, never a client-supplied identity. |
| `connection.access` | enum |  | everyone | Current server-stored connection permission. Values: `read`, `read_write`. |
| `connection.manage_url` | enum |  | everyone | Meter page for managing this connection. Values: `/app/account/connected-apps`. |
| `suggested_next_tools` | array |  | everyone | Tool names that make sense to call next given your roles. |
## FleetSummary

A fleet as seen in list_fleets.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Opaque fleet id. |
| `name` | string\|null |  | everyone | Fleet display name. |
| `city` | string\|null |  | everyone | Primary city the fleet operates in. |
| `country_iso_code` | string\|null |  | everyone | ISO 3166-1 alpha-2 country code. |
| `currency_iso_code` | string\|null |  | everyone | ISO 4217 currency the fleet prices in. |
| `timezone` | string\|null |  | everyone | IANA timezone of the fleet, e.g. "America/New_York". |
| `role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `is_operational` | boolean |  | everyone | True when onboarding is complete and billing is active; admin-only tools require this. |
| `created_at` | string\|null | ISO 8601 | everyone | When the fleet was created. |
## FleetDetail

Result of get_fleet. Drivers get public info; owners/admins also get settings and the driver invite.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Opaque fleet id. |
| `name` | string\|null |  | everyone | Fleet display name. |
| `city` | string\|null |  | everyone | Primary city the fleet operates in. |
| `country_iso_code` | string\|null |  | everyone | ISO 3166-1 alpha-2 country code. |
| `currency_iso_code` | string\|null |  | everyone | ISO 4217 currency the fleet prices in. |
| `timezone` | string\|null |  | everyone | IANA timezone of the fleet, e.g. "America/New_York". |
| `role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `is_operational` | boolean |  | everyone | True when onboarding is complete and billing is active; admin-only tools require this. |
| `created_at` | string\|null | ISO 8601 | everyone | When the fleet was created. |
| `description` | string\|null |  | everyone | Public fleet description (bio). |
| `contact_phone` | string\|null |  | everyone | Public contact phone of the fleet. |
| `dispatch_phone` | string\|null |  | everyone | Public dispatch phone of the fleet. |
| `website` | string\|null |  | everyone | Public website URL. |
| `member_count` | number |  | everyone | Number of members (all roles). |
| `vehicle_count` | number |  | everyone | Number of active fleet vehicles. |
| `service_zones` | array |  | everyone | Service/pricing zones by name. |
| `service_zones[].zone_id` | number |  | everyone | Zone id, unique within Meter. |
| `service_zones[].name` | string |  | everyone | Zone name (e.g. "Downtown", "Airport"). |
| `service_zones[].description` | string\|null |  | everyone | Optional description of the zone. |
| `ride_options` | array |  | everyone | Bookable ride options with headline fares. |
| `ride_options[].id` | string |  | everyone | Ride option id. |
| `ride_options[].name` | string |  | everyone | Ride option name (e.g. "Sedan", "Van"). |
| `ride_options[].type` | string |  | everyone | Ride option type as stored (e.g. "standard", "xl"). |
| `ride_options[].capacity` | number |  | everyone | Passenger capacity. |
| `ride_options[].default_fare` | object\|null |  | everyone | Default fare for this option, or null. |
| `ride_options[].default_fare.display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `ride_options[].default_fare.currency_code` | string |  | everyone | ISO 4217 currency of the rates below. |
| `ride_options[].default_fare.base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `ride_options[].default_fare.minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `ride_options[].default_fare.distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `ride_options[].default_fare.minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `ride_options[].default_fare.wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `ride_options[].default_fare.metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `booking_settings` | object\|null |  | owner, admin | Booking policy; null for drivers. |
| `booking_settings.dispatch_mode` | string |  | everyone | How bookings are dispatched to drivers (stored enum). |
| `booking_settings.payment_mode` | string\|null |  | everyone | Booking payment mode (stored enum), or null for the default. |
| `booking_settings.pre_payment_enabled` | boolean |  | everyone | Whether riders must authorize payment before the ride. |
| `booking_settings.min_lead_time_seconds` | number | seconds | everyone | Minimum notice for a scheduled booking. |
| `booking_settings.time_slot_minutes` | number\|null | minutes | everyone | Booking time-slot granularity, or null. |
| `booking_settings.minimum_duration_minutes` | number\|null | minutes | everyone | Minimum length of an hourly booking, or null when none is set. |
| `booking_settings.cancellation_fee_fraction` | number |  | everyone | Cancellation fee as a fraction of the fare (0-1). |
| `booking_settings.cancellation_grace_period_seconds` | number | seconds | everyone | Free-cancellation window after booking. |
| `booking_settings.individual_passenger_capacity` | number |  | everyone | Default passenger capacity for individual bookings. |
| `admin_settings` | object\|null |  | owner, admin | Operational settings; null for drivers. |
| `admin_settings.default_driver_payout_fraction` | number\|null |  | everyone | Default share of each fare paid to the driver (0-1), or null when payouts are not configured. |
| `admin_settings.allow_fleet_custom_fares` | boolean |  | everyone | Whether drivers may use custom fares. |
| `admin_settings.show_driver_locations` | boolean |  | everyone | Whether riders see live driver locations on the public booking page. |
| `admin_settings.trip_collection_mode` | string\|null |  | everyone | Deprecated: no longer affects how trip payments are collected. Kept for compatibility; may be null. |
| `admin_settings.tip_split_behavior` | string\|null |  | everyone | How tips are split between fleet and driver (stored enum), or null. |
| `admin_settings.pass_credit_card_fees_to_customer` | boolean\|null |  | everyone | Whether card fees are added to the rider total. |
| `driver_invite` | object\|null |  | owner, admin | How new drivers join this fleet; null for drivers. |
| `driver_invite.code` | string |  | everyone | Six-character invite code a driver can enter in the Meter app to join. |
| `driver_invite.url` | string |  | everyone | Invite link to share with drivers; opening it joins this fleet after sign-in. |
## FleetMember

A fleet member as listed by list_fleet_members (owners/admins only).

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `member_id` | string |  | everyone | Opaque member id (profile id). Use as `driver` in list_trips. |
| `display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `joined_at` | string\|null | ISO 8601 | everyone | When the member joined the fleet. |
| `email` | string\|null |  | owner, admin | Member email. Visible to fleet owners/admins only. |
| `phone` | string\|null |  | owner, admin | Member phone (E.164). Visible to fleet owners/admins only. |
## Vehicle

A fleet vehicle as listed by list_vehicles.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `vehicle_id` | string |  | everyone | Opaque fleet vehicle id. |
| `fleet_id` | string |  | everyone | Fleet the vehicle belongs to. |
| `make` | string\|null |  | everyone | Manufacturer, e.g. "Toyota". |
| `model` | string\|null |  | everyone | Model, e.g. "Camry". |
| `year` | string\|null |  | everyone | Model year as a string, e.g. "2021". |
| `license_plate` | string\|null |  | everyone | License plate as entered. |
| `nickname` | string\|null |  | everyone | Optional nickname the fleet gave the vehicle. |
| `color` | string\|null |  | everyone | Exterior color as entered. |
| `created_at` | string | ISO 8601 | everyone | When the vehicle was added. |
| `assigned_driver` | object\|null |  | owner, admin | Driver currently assigned to this vehicle, or null. Only resolved for fleet owners/admins; always null for drivers. |
| `assigned_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `assigned_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
## Trip

A metered trip. No GPS traces, device info or payment-provider ids.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string |  | everyone | Opaque trip id. |
| `driver` | object\|null |  | everyone | The driver who ran the meter, or null if the account was deleted. |
| `driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `fleet_id` | string\|null |  | everyone | Fleet the trip was driven for, or null for a solo (non-fleet) trip. |
| `booking_id` | string\|null |  | everyone | Linked booking id when the trip fulfilled a booking; otherwise null. |
| `started_at` | string\|null | ISO 8601 | everyone | When the meter started. |
| `ended_at` | string\|null | ISO 8601 | everyone | When the meter stopped. |
| `duration_seconds` | number\|null | seconds | everyone | Metered duration. |
| `distance_meters` | number\|null | meters | everyone | Metered distance. |
| `pickup` | object\|null |  | everyone | Where the meter started. |
| `pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `dropoff` | object\|null |  | everyone | Where the meter stopped. |
| `dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `timezone` | string\|null |  | everyone | IANA timezone the trip happened in. |
| `fare_name` | string\|null |  | everyone | Name of the fare (rate card) used. |
| `currency` | string\|null |  | everyone | Currency of the amounts below. |
| `total_minor` | number\|null | minor currency units | everyone | Receipt total including fees, tip and tax, or null if no receipt. |
| `cash_total_minor` | number\|null (optional) | minor currency units | everyone | get_trip includes the stored cash receipt total in exact currency minor units. Null means missing, malformed or unsupported currency; never infer cash from the active or card total. List pages omit this field. |
| `tip_minor` | number\|null | minor currency units | everyone | Tip included in the total, or null. |
| `fee_count` | number |  | everyone | Number of fees applied (tolls, airport fees, ...). |
| `discount_count` | number |  | everyone | Number of discounts applied. |
| `adjustment_details` | object (optional) |  | everyone | get_trip includes up to 128 fees and 128 discounts with exact removal ids. complete is false when the count or encoded byte budget omits entries. A null id cannot be removed by an agent; null money means the stored value or currency is unsupported. List pages omit these details. |
| `adjustment_details.fees` | array |  | everyone | Bounded saved adjustment entries with exact selection IDs. |
| `adjustment_details.fees[].fee_id` | string\|null |  | everyone | Saved removal id, or null when unsupported. |
| `adjustment_details.fees[].memo` | string\|null |  | everyone | Bounded saved fee label. |
| `adjustment_details.fees[].amount_minor` | number\|null | minor currency units | everyone | Stored amount in exact receipt minor units; null when unsupported. |
| `adjustment_details.fees[].taxable` | boolean\|null |  | everyone | Whether the fee is taxable, or null when unknown. |
| `adjustment_details.fees[].is_tip` | boolean\|null |  | everyone | Whether the fee is a tip, or null when unknown. |
| `adjustment_details.discounts` | array |  | everyone | Bounded saved adjustment entries with exact selection IDs. |
| `adjustment_details.discounts[].discount_id` | string\|null |  | everyone | Saved removal id, or null when unsupported. |
| `adjustment_details.discounts[].type` | enum\|null |  | everyone | Stored discount kind, or null when unsupported. Values: `fixed`, `percentage`. |
| `adjustment_details.discounts[].amount_minor` | number\|null | minor currency units | everyone | Stored amount in exact receipt minor units; null when unsupported. |
| `adjustment_details.discounts[].percentage` | number\|null |  | everyone | Percentage discount from 0 to 100; null for fixed or unsupported discounts. |
| `adjustment_details.discounts[].reason` | string\|null |  | everyone | Bounded saved discount reason. |
| `adjustment_details.complete` | boolean |  | everyone | Whether all saved entries fit the bounded response. |
| `is_paid` | boolean |  | everyone | Whether the trip is marked paid. |
| `payment_method` | string\|null |  | everyone | How the trip was paid: cash, card (Meter Pay), other, or null when not recorded. |
| `void_status` | enum\|null |  | everyone | Set when the driver asked to void the trip (void_requested) or an admin voided it (voided). Values: `void_requested`, `voided`. |
| `created_at` | string | ISO 8601 | everyone | When the trip was uploaded to Meter. |
## TripPage

Result of list_trips: a page of trips, newest first.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].trip_id` | string |  | everyone | Opaque trip id. |
| `items[].driver` | object\|null |  | everyone | The driver who ran the meter, or null if the account was deleted. |
| `items[].driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `items[].driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `items[].fleet_id` | string\|null |  | everyone | Fleet the trip was driven for, or null for a solo (non-fleet) trip. |
| `items[].booking_id` | string\|null |  | everyone | Linked booking id when the trip fulfilled a booking; otherwise null. |
| `items[].started_at` | string\|null | ISO 8601 | everyone | When the meter started. |
| `items[].ended_at` | string\|null | ISO 8601 | everyone | When the meter stopped. |
| `items[].duration_seconds` | number\|null | seconds | everyone | Metered duration. |
| `items[].distance_meters` | number\|null | meters | everyone | Metered distance. |
| `items[].pickup` | object\|null |  | everyone | Where the meter started. |
| `items[].pickup.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].pickup.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].dropoff` | object\|null |  | everyone | Where the meter stopped. |
| `items[].dropoff.name` | string\|null |  | everyone | Short place name (e.g. business or airport name), or null. |
| `items[].dropoff.address` | string\|null |  | everyone | Formatted street address, or null. |
| `items[].timezone` | string\|null |  | everyone | IANA timezone the trip happened in. |
| `items[].fare_name` | string\|null |  | everyone | Name of the fare (rate card) used. |
| `items[].currency` | string\|null |  | everyone | Currency of the amounts below. |
| `items[].total_minor` | number\|null | minor currency units | everyone | Receipt total including fees, tip and tax, or null if no receipt. |
| `items[].cash_total_minor` | number\|null (optional) | minor currency units | everyone | get_trip includes the stored cash receipt total in exact currency minor units. Null means missing, malformed or unsupported currency; never infer cash from the active or card total. List pages omit this field. |
| `items[].tip_minor` | number\|null | minor currency units | everyone | Tip included in the total, or null. |
| `items[].fee_count` | number |  | everyone | Number of fees applied (tolls, airport fees, ...). |
| `items[].discount_count` | number |  | everyone | Number of discounts applied. |
| `items[].adjustment_details` | object (optional) |  | everyone | get_trip includes up to 128 fees and 128 discounts with exact removal ids. complete is false when the count or encoded byte budget omits entries. A null id cannot be removed by an agent; null money means the stored value or currency is unsupported. List pages omit these details. |
| `items[].adjustment_details.fees` | array |  | everyone | Bounded saved adjustment entries with exact selection IDs. |
| `items[].adjustment_details.fees[].fee_id` | string\|null |  | everyone | Saved removal id, or null when unsupported. |
| `items[].adjustment_details.fees[].memo` | string\|null |  | everyone | Bounded saved fee label. |
| `items[].adjustment_details.fees[].amount_minor` | number\|null | minor currency units | everyone | Stored amount in exact receipt minor units; null when unsupported. |
| `items[].adjustment_details.fees[].taxable` | boolean\|null |  | everyone | Whether the fee is taxable, or null when unknown. |
| `items[].adjustment_details.fees[].is_tip` | boolean\|null |  | everyone | Whether the fee is a tip, or null when unknown. |
| `items[].adjustment_details.discounts` | array |  | everyone | Bounded saved adjustment entries with exact selection IDs. |
| `items[].adjustment_details.discounts[].discount_id` | string\|null |  | everyone | Saved removal id, or null when unsupported. |
| `items[].adjustment_details.discounts[].type` | enum\|null |  | everyone | Stored discount kind, or null when unsupported. Values: `fixed`, `percentage`. |
| `items[].adjustment_details.discounts[].amount_minor` | number\|null | minor currency units | everyone | Stored amount in exact receipt minor units; null when unsupported. |
| `items[].adjustment_details.discounts[].percentage` | number\|null |  | everyone | Percentage discount from 0 to 100; null for fixed or unsupported discounts. |
| `items[].adjustment_details.discounts[].reason` | string\|null |  | everyone | Bounded saved discount reason. |
| `items[].adjustment_details.complete` | boolean |  | everyone | Whether all saved entries fit the bounded response. |
| `items[].is_paid` | boolean |  | everyone | Whether the trip is marked paid. |
| `items[].payment_method` | string\|null |  | everyone | How the trip was paid: cash, card (Meter Pay), other, or null when not recorded. |
| `items[].void_status` | enum\|null |  | everyone | Set when the driver asked to void the trip (void_requested) or an admin voided it (voided). Values: `void_requested`, `voided`. |
| `items[].created_at` | string | ISO 8601 | everyone | When the trip was uploaded to Meter. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
