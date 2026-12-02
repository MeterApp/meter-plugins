# Meter tools reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../tools.md) for all definitions.

## run_read_tool

**Run a Meter read tool** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only

Execute a discovered read tool with its original arguments. The target's input validation, account and record permissions, kill switch, read quota and output limits still apply. Refuses writes, handoffs and nested dispatch tools; discovery never authorizes a hidden target.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `tool` | string | yes |  | Concrete tool name returned by find_tools; nested dispatch is refused. |
| `arguments` | object | yes |  | Original target arguments. Write preview and confirmation fields, including dry_run and proposal_id, belong inside this object. |

Example:

```json
{"name":"run_read_tool","arguments":{"tool":"get_fleet","arguments":{}}}
```
## run_write_tool

**Run a Meter write tool** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`)

Execute a discovered write tool with its original arguments through the normal guarded saved-proposal flow. Preview with arguments.dry_run=true and show all changes; confirmation requires the target's saved proposal. Target permissions, connection grants, quotas and kill switches still apply. Refuses reads, handoffs and nested dispatch tools.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `tool` | string | yes |  | Concrete tool name returned by find_tools; nested dispatch is refused. |
| `arguments` | object | yes |  | Original target arguments. Write preview and confirmation fields, including dry_run and proposal_id, belong inside this object. |

Example:

```json
{"name":"run_write_tool","arguments":{"tool":"update_my_profile","arguments":{"first_name":"Ada","dry_run":true}}}
```
## list_change_requests

**List my assistant changes** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `ChangeRequestPage`

Read the signed-in person’s assistant change history. Filter by exact proposal id, status, tool, or creation time; use the returned cursor for older entries. Fleet owners cannot read another person’s assistant history. Returns previewed field changes and safe outcome metadata, never stored tool input, internal identifiers, raw results or internal errors. This read does not confirm or repeat a change.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | string (uuid) | no |  | Exact proposal id for meter changes show; still restricted to the signed-in actor. |
| `status` | "proposed" \| "applying" \| "applied" \| "declined" \| "expired" \| "stale" \| "failed" | no |  | Only include this proposal status. |
| `tool` | string | no |  | Only include changes proposed by this exact tool name. |
| `since` | string (date-time) | no |  | Only include proposals created at or after this ISO timestamp. |
| `limit` | integer | no | `25` | Maximum entries, 1–50; default 25. |
| `cursor` | string | no |  | Opaque next_cursor returned by the previous page. |

Example:

```json
{"name":"list_change_requests","arguments":{"limit":25}}
```
## whoami

**Who am I** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `Whoami`

Call this first. Returns the signed-in person: profile (their own name, email and phone), every fleet they belong to with their role (owner, admin or driver), whether they are a rider, a plain-language list of what they can read here, and suggested_next_tools. Use it to decide which fleet_id to use and which tools apply; do not call it repeatedly in one session. Any signed-in user may call it.

No arguments.

Example:

```json
{"name":"whoami","arguments":{}}
```
## describe_api

**Describe the Meter MCP API** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only

Read API documentation only; never executes another tool or changes account data. Every authorized operation is advertised separately by tools/list with its own input schema and annotations. Without arguments returns a compact domain index with tool counts and listed tool names. With domain, describes that domain's tools, access, risk and sensitive-field escalations. With tool, returns full detail including arguments, an example call and result fields. Choose domain or tool. Responses are capped at 64 KB; use explain_data with a tool and field for more focused result-field documentation. Free and available to any signed-in user.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `domain` | "meta" \| "account" \| "billing" \| "meter_pay" \| "fleet" \| "members" \| "vehicles" \| "fares" \| "bookings" \| "quotes" \| "trips" \| "customers" \| "accounting" \| "insights" \| "storefront" \| "help" \| "feedback" | no |  | A domain whose tools should be described. Choose domain or tool; omit both for the compact domain index. |
| `tool` | string | no |  | A tool name to describe in detail (arguments, personas, risk, example call, result fields). Choose tool or domain; omit both for the domain index. |

Example:

```json
{"name":"describe_api","arguments":{"tool":"list_trips"}}
```
## explain_data

**Explain result fields** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only

Self-documentation for data. Given a tool name (and optionally a field name or dot path) returns the meaning, JSON type, unit (minor currency units, seconds, meters, ISO 8601), allowed enum values and role visibility of the fields in that tool's result, generated from the same schemas the server validates against. Use it before interpreting money, statuses or timestamps for a human. Free and available to any signed-in user.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `tool` | string | yes |  | The tool whose result you want explained, e.g. "list_trips". |
| `field` | string | no |  | A field name or dot path inside the result, e.g. "total_minor" or "items.pickup.address". Omit for every field. |

Example:

```json
{"name":"explain_data","arguments":{"tool":"list_trips","field":"total_minor"}}
```
## update_my_profile

**Update my profile** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `MyProfileWrite`

Change the signed-in person's OWN profile: first and last name, business name printed on receipts, preferred navigation app, and (with Meter Pro or a Fleet plan) hiding contact details on receipts and passing card fees to riders. Any signed-in user may call it; it can never change another person's profile. Email or phone changes need verification: use get_action_link with change_email or change_phone. Never changes role, fleet membership, payouts, subscription or verification data. Send only the fields to change and preview with dry_run: true before confirming the saved proposal_id with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `first_name` | string | no |  | Your first name. An empty string clears it. |
| `last_name` | string | no |  | Your last name. An empty string clears it. |
| `company_name` | string \| null | no |  | Business name printed on your receipts. Null to clear. |
| `preferred_navigation_provider` | "in_app" \| "apple_maps" \| "google_maps" \| "waze" \| "naver_maps" | no |  | Navigation app the meter opens for directions. |
| `hide_contact_on_receipt` | boolean | no |  | Hide your phone and email on rider receipts. Requires Meter Pro or a Fleet plan. |
| `pass_credit_card_fees_to_customer` | boolean | no |  | Add the Meter Pay card fee to the rider total instead of absorbing it. Requires Meter Pro or a Fleet plan. |

Example:

```json
{"name":"update_my_profile","arguments":{"dry_run":true,"first_name":"Ada","preferred_navigation_provider":"google_maps"}}
```
## update_my_availability

**Update my weekly availability** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `DriverAvailabilityWrite`

Replace the signed-in driver's OWN weekly availability (the hours riders may book them for, per ISO weekday 1 = Monday to 7 = Sunday, as HH:MM shifts in an IANA timezone). The whole week is replaced: days omitted or given an empty shifts list become unavailable, so include every day the driver works. Shifts must end after they start and may not overlap. Any signed-in user may call it; it never changes another driver's schedule and does not affect fleet booking hours (use update_booking_settings for fleet policy). Preview with dry_run: true to see which days change.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `timezone` | string | no |  | IANA timezone the shift times are in, e.g. "America/Chicago". Defaults to your current schedule timezone. |
| `days` | array of object | yes |  | The full weekly schedule. Every listed day is replaced; days not listed become unavailable. Each day_of_week at most once. |

Example:

```json
{"name":"update_my_availability","arguments":{"dry_run":true,"timezone":"America/Chicago","days":[{"day_of_week":1,"shifts":[{"start_time":"08:00","end_time":"18:00"}]},{"day_of_week":6,"shifts":[{"start_time":"10:00","end_time":"14:00"},{"start_time":"20:00","end_time":"23:30"}]}]}}
```
## get_my_driver_site

**Get my driver website settings** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `DriverSite`

Read the signed-in solo driver's public website address, business name, biography, service area, accent color and phone visibility.

No arguments.

Example:

```json
{"name":"get_my_driver_site","arguments":{}}
```
## update_my_driver_site

**Update my driver website settings** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `DriverSiteSettingsWrite`

Create or edit the signed-in solo driver's website, including its public address, content and phone visibility. Preview with dry_run: true and confirm the saved proposal. Old addresses still redirect after renaming.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `slug` | string | no |  | Public address segment. Required for a new site; past addresses continue to redirect. |
| `business_name` | string \| null | no |  | Public business name. Null uses the driver's name. |
| `bio` | string \| null | no |  | Public biography. Null clears it. |
| `service_area` | string \| null | no |  | Public service area description. Null clears it. |
| `primary_color` | string \| null | no |  | Public accent color as #RRGGBB. Null restores the default. |
| `show_phone` | boolean | no |  | Allow displaying your phone number on your public site. |

Example:

```json
{"name":"update_my_driver_site","arguments":{"service_area":"Downtown and the airport","dry_run":true}}
```
## get_my_booking_settings

**Get my personal booking settings** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `PersonalBookingSettings`

Read the signed-in solo driver's booking fares, payment and cancellation policy, pickup notice, weekly booking hours, passenger capacity and buffers. Fleet members use get_fleet for fleet booking policy.

No arguments.

Example:

```json
{"name":"get_my_booking_settings","arguments":{}}
```
## update_my_booking_settings

**Update my personal booking settings** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `PersonalBookingSettingsWrite`

Change the signed-in solo driver's personal booking policy, fares, availability, capacity or buffers. Send only intended settings and preview with dry_run: true. Apply only with the saved proposal after confirmation. This never edits a fleet's booking policy.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `booking_fare_id` | string (uuid) \| null | no |  | Personal point-to-point fare ID from list_fares. Null disables point-to-point bookings. |
| `time_booking_fare_id` | string (uuid) \| null | no |  | Personal hourly fare ID from list_fares. Null disables hourly bookings. |
| `payment_mode` | "payments_optional" \| "pre_payment_required" | no |  | Whether riders pay after the trip or must authorize payment upfront. |
| `min_lead_time_seconds` | integer | no |  | Minimum notice before pickup in seconds. |
| `time_slot_minutes` | "15" \| "30" \| "45" \| "60" \| null | no |  | Hourly booking slot size in minutes. Null clears it. |
| `minimum_duration_minutes` | integer \| null | no |  | Minimum hourly booking duration in minutes. Use a multiple of the slot size. Null clears it. |
| `cancellation_grace_period_seconds` | "0" \| "300" \| "600" \| "1800" \| "3600" \| "21600" \| "43200" \| "86400" | no |  | Free cancellation window in seconds. |
| `cancellation_fee_fraction` | number | no |  | Cancellation fee as a fraction of the fare. |
| `cancellation_fee_minimum_unit_amount` | integer | no |  | Minimum cancellation fee in minor units of the booking fare currency. |
| `individual_passenger_capacity` | integer | no |  | Maximum passengers for a personal booking. |
| `availability` | array of object | no |  | Weekly personal booking hours. Include all seven days to set the full schedule. Omitted days preserve their current hours. |
| `availability_timezone` | string | no |  | IANA timezone for weekly booking hours. |
| `booking_buffer_minutes` | "0" \| "15" \| "30" \| "45" \| "60" | no |  | Extra minutes between bookings. |
| `travel_time_buffer_enabled` | boolean | no |  | Add drive time to the buffer between bookings. |

Example:

```json
{"name":"update_my_booking_settings","arguments":{"min_lead_time_seconds":7200,"dry_run":true}}
```
## get_my_notification_preferences

**Get my notification preferences** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `NotificationPreferences`

Read your notification categories, enabled channels and quiet hours. Filter by category or delivery channel if useful. Shows which settings are required for your account role.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `category_key` | string | no |  | A category identifier returned by get_my_notification_preferences. |
| `channel` | "email" \| "sms" \| "whatsapp" \| "push" | no |  |  |

Example:

```json
{"name":"get_my_notification_preferences","arguments":{"channel":"push"}}
```
## update_my_notification_preference

**Update my notification preference** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `NotificationPreferenceWrite`

Set delivery or quiet hours for one of your own notification categories and channels. Read its identifier first. Required delivery cannot be turned off. Preview with dry_run: true, then confirm the saved proposal.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `category_key` | string | yes |  | A category identifier returned by get_my_notification_preferences. |
| `channel` | "email" \| "sms" \| "whatsapp" \| "push" | yes |  |  |
| `enabled` | boolean | no |  | Enable or disable the selected channel for this category. |
| `quiet_hours` | object \| null | no |  | Set quiet hours for this preference. Null clears them. |

Example:

```json
{"name":"update_my_notification_preference","arguments":{"category_key":"message_fleet","channel":"push","quiet_hours":null,"dry_run":true}}
```
## list_fleets

**List my fleets** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner` · read-only · returns `FleetSummary`

List the fleets the caller belongs to with their role and whether each fleet is operational (onboarded and billing active). Use it to pick a fleet_id when whoami shows more than one fleet. Returns FleetSummary items with name, city, country, currency and timezone. Riders and solo drivers get an empty list. Any signed-in user may call it. Page with cursor and limit (max 100).

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |

Example:

```json
{"name":"list_fleets","arguments":{}}
```
## get_fleet

**Get fleet details** · personas: `fleet_driver, fleet_admin, fleet_owner` · read-only · returns `FleetDetail`

Describe one fleet: public info (name, city, currency, timezone, contact and dispatch phones, website, description), service zones by name, bookable ride options with headline fare rates, and member and vehicle counts. Owners and admins additionally get booking_settings (dispatch and payment policy, lead time, cancellation terms), admin_settings (payout fraction, collection mode) and driver_invite (the code and link that add new drivers to the fleet). Drivers get the public part only. Requires membership in the fleet. Do not use it to list members or vehicles; use list_fleet_members and list_vehicles.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |

Example:

```json
{"name":"get_fleet","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111"}}
```
## update_fleet_settings

**Update fleet settings** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `FleetSettingsWrite`

Update the fleet profile and public contact details, including its display name, description, phone numbers, website link, city, country, region, currency, time zone, brand colors, or a previously generated icon. You can also set rider visibility of driver locations, permission to use custom fares, and out-of-zone pickup and drop-off rules. Owners and admins only. Send the fields you intend to change. Preview with dry_run: true, then confirm using the saved proposal_id and the same settings.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `name` | string | no |  | Fleet display name shown to riders. |
| `description` | string \| null | no |  | Public description shown on the booking page. Use null to clear. |
| `contact_phone` | string \| null | no |  | Public contact phone riders can call. Use null to clear. |
| `contact_whatsapp` | string \| null | no |  | Public WhatsApp number. Use null to clear. |
| `dispatch_phone` | string \| null | no |  | Dispatch desk phone number. Use null to clear. |
| `website` | string \| null | no |  | Public website URL including https://. Use null to clear. |
| `city` | string | no |  | Primary city the fleet operates in. |
| `country_iso_code` | string | no |  | ISO 3166-1 alpha-2 country code, e.g. "US". |
| `region_iso_code` | string \| null | no |  | ISO 3166-2 region/state code, e.g. "TX". Use null to clear. |
| `currency_iso_code` | string | no |  | ISO 4217 currency code, e.g. "USD". Changing it does not convert existing fares. |
| `timezone` | string | no |  | IANA timezone, e.g. "America/Chicago". |
| `primary_color` | string \| null | no |  | Brand primary color as #RRGGBB. Use null to clear. |
| `secondary_color` | string \| null | no |  | Brand secondary color as #RRGGBB. Use null to clear. |
| `show_driver_locations` | boolean | no |  | Whether riders see live driver locations on the public booking page. |
| `allow_fleet_custom_fares` | boolean | no |  | Whether drivers may run the meter with their own custom fares. |
| `allow_outside_origin_pickup` | boolean | no |  | Whether riders may request pickups outside the service zones. |
| `allow_outside_destination_dropoff` | boolean | no |  | Whether riders may request drop-offs outside the service zones. |
| `icon_id` | string | no |  | generate_fleet_icons option to use as the app icon. |

Example:

```json
{"name":"update_fleet_settings","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","dry_run":true,"contact_phone":"+1 512 555 0100","website":"https://fleet-x.example"}}
```
## get_onboarding_checklist

**Get fleet onboarding checklist** · personas: `fleet_admin, fleet_owner` · read-only · returns `OnboardingChecklist`

Setup progress for a fleet the caller administers, as a checklist: fleet profile (name, contact, country, currency), brand icon, service area, at least one ride option with a fare, booking settings, at least one vehicle, at least one driver, payouts connected (a yes/no only), a shareable booking link, and the first booking received. Each item says whether it is done, whether riders can book without it, and how to complete it: the MCP tool to call (update_fleet_settings, update_ride_option, update_booking_settings, assign_vehicle) or the web page to send the human to. Also returns booking_page_status and the public booking URL. Owners and admins only; works on fleets that are not operational yet. Use it to drive a new fleet to its first booking.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |

Example:

```json
{"name":"get_onboarding_checklist","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111"}}
```
## list_fleet_members

**List fleet members** · personas: `fleet_admin, fleet_owner` · read-only · returns `FleetMember`

List every member of a fleet with member_id, display name, role (owner, admin, driver), join date, email and phone. Owners and admins of an operational fleet only; drivers receive a permission error. Use member_id as the `driver` argument of list_trips or to match drivers in bookings and accounting. Optional role filter. Page with cursor and limit (max 100). Do not use it to find riders; riders are not fleet members.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `role` | "owner" \| "admin" \| "driver" | no |  | Only members with this role. |

Example:

```json
{"name":"list_fleet_members","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","role":"driver"}}
```
## get_join_link

**Invite drivers: join link and code** · personas: `fleet_admin, fleet_owner` · read-only · returns `FleetJoinLink`

Return the fleet's driver invite: the six-character join code and the invite link to share by text or email. A driver who opens the link (or enters the code in the Meter app) signs in or creates an account and joins the fleet as a driver; this is how people who already have a Meter account join. Owners and admins only, also while the fleet is still completing setup. Use rotate_join_code if the link was shared too widely; use add_fleet_driver to create an account for someone instead.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |

Example:

```json
{"name":"get_join_link","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111"}}
```
## rotate_join_code

**Reset (rotate) the driver invite code** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `FleetJoinLinkWrite`

Replace the fleet's driver join code with a new random one and return the new code and invite link. The old code, link and printed QR codes stop working immediately, so anyone you invited who has not joined yet needs the new link; current members are not affected. Owners and admins only, also while the fleet is still completing setup. Preview with dry_run: true, tell the human the old link will stop working, then confirm with the saved proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"rotate_join_code","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","dry_run":true}}
```
## remove_fleet_member

**Remove a driver or admin from the fleet** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `FleetMemberRemovalWrite`

Remove one driver or admin (member_id from list_fleet_members) from the fleet, as the console's Remove button does. They lose access to the fleet, its bookings and its messages at once; bookings assigned to them go back to unassigned; fleet-provided Meter Pro access ends and the fleet's seat billing is updated. Their past trips and the membership history are kept. The owner cannot be removed (deleting the fleet is the owner's exit). Owners and admins of an operational fleet only. Preview with dry_run: true, show who is removed and how many assigned bookings are released, then confirm with the saved proposal_id. They can rejoin later only through the invite link from get_join_link.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `member_id` | string (uuid) | yes |  | member_id from list_fleet_members. |

Example:

```json
{"name":"remove_fleet_member","arguments":{"member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb","dry_run":true}}
```
## update_member_name

**Rename a driver or member** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `FleetMemberNameWrite`

Change a fleet member's first and last name as shown to the fleet, riders and on receipts, as the console's member editor does. Both names are required. Owners and admins of an operational fleet only; the member must belong to the fleet. Email and phone are changed by the member themselves. Preview with dry_run: true, show the change, then confirm with the saved proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `member_id` | string (uuid) | yes |  | member_id from list_fleet_members. |
| `first_name` | string | yes |  |  |
| `last_name` | string | yes |  |  |

Example:

```json
{"name":"update_member_name","arguments":{"member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb","first_name":"Maria","last_name":"Lopez","dry_run":true}}
```
## get_membership_events

**Fleet membership history (joins, removals, role changes)** · personas: `fleet_admin, fleet_owner` · read-only · returns `MembershipEventPage`

List the fleet's membership history, newest first: who joined, left or was removed (reason), role changes and payout-share changes, with who made each change. Includes former members. Optional member_id and event_type filters; page with cursor and limit (max 100). Owners and admins of an operational fleet only.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `member_id` | string (uuid) | no |  | Only events about this member (current or former). |
| `event_type` | "joined" \| "left" \| "role_changed" \| "payout_fraction_changed" | no |  | Only this kind of event. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |

Example:

```json
{"name":"get_membership_events","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","event_type":"left"}}
```
