# Meter tools reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../tools.md) for all definitions.

## set_member_online_state

**Force a driver online or kick offline** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `MemberOnlineRequestWrite`

Ask a fleet member's Meter app to go online (online: true; a silent push to their devices, which only works if the app can receive notifications) or take them offline (online: false; ends their current online session), as the console's Force online / Kick offline buttons do. The result says how many devices were asked; it does not confirm the app acted. Owners and admins of an operational fleet only; the member must belong to the fleet. Preview with dry_run: true, then confirm with the saved proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `member_id` | string (uuid) | yes |  | member_id from list_fleet_members. |
| `online` | boolean | yes |  | true asks the driver's Meter app to go online; false takes them offline. |

Example:

```json
{"name":"set_member_online_state","arguments":{"member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb","online":false,"dry_run":true}}
```
## list_member_documents

**List driver documents** · personas: `fleet_admin, fleet_owner` · read-only · returns `MemberDocumentsPage`

Show each fleet member's driver documents (license, insurance, registration, vehicle photo): whether each was uploaded, how many photos, whether it is verified, and its expiry date and whether it has expired. Never returns document images, tax ids or license numbers; the photos are viewable only in the console. Give member_id for one member, or page through all members with cursor and limit (max 100). Owners and admins of an operational fleet only. Approve or un-approve with review_member_document; to upload a document for a member, give the human the edit_fleet_member link from get_action_link (target_id = member_id).

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `member_id` | string (uuid) | no |  | Only this member. Omit to page through every member. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |

Example:

```json
{"name":"list_member_documents","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111","member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"}}
```
## review_member_document

**Approve or reject a driver document** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `MemberDocumentsWrite`

Mark one of a fleet member's uploaded documents (license, insurance, registration or vehicle_photo) verified (verified: true) or not verified (false), as the console's document review does. Only documents that were uploaded can be reviewed; check list_member_documents first and have the human look at the photos in the console before approving. Owners and admins of an operational fleet only. Preview with dry_run: true, then confirm with the saved proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `member_id` | string (uuid) | yes |  | member_id from list_fleet_members. |
| `document_type` | "license" \| "insurance" \| "registration" \| "vehicle_photo" | yes |  | Which document to approve or un-approve. |
| `verified` | boolean | yes |  | true approves (verifies) the document; false marks it not verified. |

Example:

```json
{"name":"review_member_document","arguments":{"member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb","document_type":"license","verified":true,"dry_run":true}}
```
## list_vehicles

**List fleet vehicles** · personas: `fleet_driver, fleet_admin, fleet_owner` · read-only · returns `Vehicle`

List the active vehicles of a fleet: make, model, year, license plate, nickname and color. Owners and admins also see assigned_driver (who currently drives each vehicle); for drivers that field is always null. Requires membership in the fleet. Vehicles that were removed from the fleet are not returned. Page with cursor and limit (max 100). Use get_fleet for the vehicle count only.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |

Example:

```json
{"name":"list_vehicles","arguments":{"fleet_id":"11111111-1111-4111-8111-111111111111"}}
```
## assign_vehicle

**Assign or unassign a fleet vehicle** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `VehicleAssignmentWrite`

Assign a fleet vehicle (vehicle_id from list_vehicles) to a fleet member (member_id from list_fleet_members), replacing whoever drives it today and releasing any other vehicle that member was assigned; or send member_id: null to unassign the current driver. Owners and admins only, also while the fleet is still completing setup (a fleet whose billing has lapsed returns fleet_not_operational). The member must belong to the same fleet. Returns the vehicle with its assigned_driver after the change. Edit or remove vehicles with update_vehicle or remove_vehicle. Preview with dry_run: true, show all assignment changes, then confirm with the saved proposal_id.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vehicle_id` | string (uuid) | yes |  | Vehicle id from list_vehicles. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `member_id` | string (uuid) \| null | yes |  | The driver to assign (member_id from list_fleet_members), or null to unassign whoever currently drives the vehicle. |

Example:

```json
{"name":"assign_vehicle","arguments":{"vehicle_id":"55555555-5555-4555-8555-555555555555","fleet_id":"11111111-1111-4111-8111-111111111111","member_id":"bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb","dry_run":true}}
```
## update_vehicle

**Edit a fleet vehicle** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `VehicleUpdateWrite`

Change a fleet vehicle's details (vehicle_id from list_vehicles): model year, make and model (checked against the vehicle catalog), plate, nickname, color, passenger and luggage capacity, wheelchair access and pet friendliness. Send only the fields to change; null clears plate, nickname or color. Owners and admins only, also while the fleet is still completing setup. Does not change who drives it (use assign_vehicle). Preview with dry_run: true, show the changes, then confirm with the saved proposal_id and identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vehicle_id` | string (uuid) | yes |  | Vehicle id from list_vehicles. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `year` | string | no |  | Model year, e.g. "2022". |
| `make` | string | no |  | Manufacturer, e.g. "Toyota". |
| `model` | string | no |  | Model, e.g. "Sienna". |
| `license_plate` | string \| null | no |  | New plate, or null to clear. |
| `nickname` | string \| null | no |  | Short name drivers know the vehicle by, e.g. "Van 2"; null clears it. |
| `color` | string \| null | no |  | Exterior color, or null to clear. |
| `passenger_capacity` | integer | no |  | Seats available to riders. |
| `luggage_capacity` | integer | no |  | Large bags it fits. |
| `wheelchair_accessible` | boolean | no |  |  |
| `pet_friendly` | boolean | no |  |  |

Example:

```json
{"name":"update_vehicle","arguments":{"vehicle_id":"55555555-5555-4555-8555-555555555555","nickname":"Van 2","passenger_capacity":7,"dry_run":true}}
```
## remove_vehicle

**Remove a fleet vehicle** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `VehicleRemovalWrite`

Remove a vehicle from the fleet (vehicle_id from list_vehicles), as the console's Delete vehicle does: it disappears from list_vehicles and the driver assigned to it is unassigned. Past trips keep their vehicle details. Owners and admins only, also while the fleet is still completing setup. Preview with dry_run: true, show the vehicle and its current driver, then confirm with the saved proposal_id. To re-add it later use create_vehicle.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `vehicle_id` | string (uuid) | yes |  | Vehicle id from list_vehicles. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"remove_vehicle","arguments":{"vehicle_id":"55555555-5555-4555-8555-555555555555","dry_run":true}}
```
## update_ride_option

**Update a ride option and its fare** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideOptionWrite`

Edit an existing bookable ride option (vehicle class) of a fleet: its name and passenger capacity, and the rates of its default fare (base, minimum, per-mile/km distance rate, per-minute rate, waiting rate, tax rate, metric vs imperial, display name). Rates are in major currency units as shown in the console (2.75 = $2.75) and must be 0 to 10000. Owners and admins only, also while the fleet is still completing setup (a fleet whose billing has lapsed returns fleet_not_operational). Edits are audited like the console's and apply to every ride option sharing that fare; official tariffs are read-only. Create or delete options with create_ride_option / delete_ride_option. Preview with dry_run: true first.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `ride_option_id` | string (uuid) | yes |  | Ride option id from get_fleet ride_options[].id. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `name` | string | no |  | Ride option name shown to riders, e.g. "Sedan". |
| `capacity` | integer | no |  | Passenger capacity, 1 to 60. |
| `fare` | object | no |  | Fare (rate card) fields to change on the ride option's default fare. Only send the fields you intend to change. |

Example:

```json
{"name":"update_ride_option","arguments":{"ride_option_id":"44444444-4444-4444-8444-444444444444","fleet_id":"11111111-1111-4111-8111-111111111111","dry_run":true,"fare":{"base":3.5,"distance_rate":2.75,"minute_rate":0.5}}}
```
## create_ride_option

**Create a ride option** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideOptionStateWrite`

Create one fleet ride option with an existing default fare. Owners/admins, including setup fleets. Preview with dry_run: true first; show fleet, name, capacity, booking type and complete selected fare pricing, then confirm the saved proposal with identical arguments. Does not edit or copy the fare. Advanced pricing that cannot be shown completely requires the Meter pricing editor.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `name` | string | yes |  | Name shown to riders. |
| `capacity` | integer | yes |  | Passenger capacity, from 1 to 60. |
| `type` | "POINT_TO_POINT" \| "TIME" \| "METERED" | yes |  | Point-to-point, hourly or metered booking type. |
| `fare_id` | string (uuid) | yes |  | Default fare from list_fares/get_fare. Existing pricing is preserved. |
| `service_class` | "standard" \| "xl" \| "premium" \| "premium_suv" \| "van" \| "accessible" \| "pet_friendly" \| "custom" | no |  | Ride option type. Omit to let Meter infer it from the name and capacity (custom when nothing matches). |
| `luggage_capacity` | integer | no |  | Bags the option is sold with. |
| `requirements` | object | no |  | Extra vehicle requirements beyond the type's own. |

Example:

```json
{"name":"create_ride_option","arguments":{"name":"Sedan","capacity":4,"type":"POINT_TO_POINT","fare_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## delete_ride_option

**Delete a ride option** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideOptionStateWrite`

Permanently remove a fleet ride option. Preview with dry_run: true: the exact option, fleet, associated zone mappings and dynamic policies removed, and detached quote previews. Show these consequences and obtain explicit confirmation of the saved proposal with identical arguments. Existing trips are not repriced.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `ride_option_id` | string (uuid) | yes |  | Existing ride option identifier from get_fleet. |

Example:

```json
{"name":"delete_ride_option","arguments":{"ride_option_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## list_zone_fares

**List zone fare mappings** · personas: `fleet_admin, fleet_owner` · read-only · returns `ZoneFarePage`

Read one page of fleet zone fare references. Null destination matches any destination; null ride option is the default mapping. Read fares separately for complete amounts, currency and units. Owners/admins only.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `limit` | integer | no | `50` | Maximum mappings on this page, from 1 to 100. |
| `cursor` | string (uuid) | no |  | Next cursor returned by the previous mapping page. |

Example:

```json
{"name":"list_zone_fares","arguments":{}}
```
## set_zone_fare

**Set a zone fare mapping** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `ZoneFareWrite`

Set or remove one exact fleet pickup/destination/ride-option fare mapping. One default mapping (ride_option_id null) covers every ride option without its own mapping, so do not create one mapping per ride option for the same price; each direction is a separate mapping. Preview with dry_run: true first and show the old/new selected fares with complete pricing, currency and units; confirm the saved proposal with identical arguments. Null fare removes the mapping. Concurrent mapping, fare or scope changes require a fresh preview.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `start_zone_id` | integer | yes |  | Pickup zone identifier from get_fleet. |
| `end_zone_id` | integer \| null | yes |  | Destination zone identifier; null means any destination. |
| `ride_option_id` | string (uuid) \| null | yes |  | Existing ride option identifier, or null for the default mapping, which prices every ride option that has no mapping of its own for this pickup and destination. Use null to price all ride options alike; set a ride option only to override it. |
| `fare_id` | string (uuid) \| null | yes |  | Existing fare, or null to remove this exact mapping. Null destination means any destination; null ride option means the default mapping. |

Example:

```json
{"name":"set_zone_fare","arguments":{"start_zone_id":1,"end_zone_id":null,"ride_option_id":null,"fare_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## delete_service_zone

**Delete an unused service zone** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `ServiceZoneWrite`

Remove a service zone from a fleet you administer. Zone pricing rules must be removed before deleting a zone that they reference. Preview with dry_run: true and confirm the saved proposal.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `zone_id` | integer | yes |  | Existing service zone ID from list_service_zones. |

Example:

```json
{"name":"delete_service_zone","arguments":{"zone_id":12,"dry_run":true}}
```
## find_zone_boundary

**Find a service zone boundary** · personas: `fleet_admin, fleet_owner` · read-only · returns `ZoneBoundary`

Map a plain-language area (city, county, state, ZIP code, borough, neighborhood, airport, or includes and exclusions of these) to its official land boundary. Takes up to two minutes. Returns a boundary_id for save_service_zone when accepted, or a reason when the description is ambiguous or not found. Saves nothing. Owners/admins only.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `description` | string | yes |  | Plain description of the real area: a city, county, ZIP code, borough, neighborhood, airport or a combination, e.g. "Manhattan plus LaGuardia Airport" or "Miami-Dade County except Miami Beach". |
| `country` | string | no |  | ISO 3166-1 alpha-2 country; defaults to the fleet's country. |

Example:

```json
{"name":"find_zone_boundary","arguments":{"description":"Manhattan plus LaGuardia Airport","country":"US"}}
```
## save_service_zone

**Save a service zone** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `ServiceZoneWrite`

Add a fleet service zone, or redraw an existing one (zone_id), from an accepted find_zone_boundary result. Service zones limit where riders can book and select zone fares. Preview with dry_run: true and show the zone name and area, then confirm the saved proposal with identical arguments. Owners/admins only.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `boundary_id` | string (uuid) | yes |  | Accepted boundary_id returned by find_zone_boundary. |
| `name` | string | yes |  | Zone name shown in pricing, e.g. "Manhattan". |
| `zone_id` | integer | no |  | Existing zone from get_fleet to redraw; omit to add a new zone. |

Example:

```json
{"name":"save_service_zone","arguments":{"boundary_id":"44444444-4444-4444-8444-444444444444","name":"Manhattan","dry_run":true}}
```
## list_promo_codes

**List promo codes** · personas: `fleet_admin, fleet_owner` · read-only · returns `PromoCodeList`

List the fleet's booking promo codes with discount, currency, limits, expiry, status and usage (redemptions, total discount, emails sent). Amounts are integer minor currency units. Owners/admins only. Chain create_promo_code, update_promo_code, disable_promo_code or email_promo_code.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `status` | "all" \| "redeemable" \| "active" \| "revoked" | no | `"all"` | redeemable: active and unexpired; active/revoked: by saved status; all (default). |

Example:

```json
{"name":"list_promo_codes","arguments":{"status":"redeemable"}}
```
## create_promo_code

**Create a promo code** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `PromoCodeWrite`

Create a fleet booking promo code riders enter at checkout: a fixed amount (minor units) or a percentage off, with optional cap, minimum fare, expiry and usage limits. The code and discount cannot change later; create a new code for a different offer. Owners/admins only. Preview with dry_run: true, show every change to the human, then confirm the saved proposal with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `code` | string | yes |  | Code riders enter, 2-64 letters, numbers, - or _ (stored uppercase), e.g. "SUMMER15". |
| `discount_type` | "fixed" \| "percentage" | yes |  | fixed: a set amount off; percentage: a share of the fare. |
| `discount_percentage` | number | no |  | Percentage off for percentage codes, e.g. 15. |
| `discount_unit_amount` | integer | no |  | Amount off for fixed codes, in integer minor currency units (e.g. 500 = $5.00). |
| `max_discount_unit_amount` | integer | no |  | Cap on a percentage discount, in integer minor currency units. |
| `min_fare_unit_amount` | integer | no |  | Minimum fare the code applies to, in integer minor currency units (e.g. 2000 = $20.00). |
| `currency_code` | string | no |  | ISO 4217 currency of the amounts; required whenever an amount is given. Use the fleet currency. |
| `expires_at` | string (date-time) | no |  | Future ISO 8601 expiry with offset, e.g. "2026-12-31T23:59:59Z". |
| `total_usage_limit` | integer | no |  | Maximum redemptions across all riders. |
| `per_rider_usage_limit` | integer | no |  | Maximum redemptions per rider, e.g. 1. |

Example:

```json
{"name":"create_promo_code","arguments":{"code":"SUMMER15","discount_type":"percentage","discount_percentage":15,"max_discount_unit_amount":1000,"currency_code":"USD","per_rider_usage_limit":1,"dry_run":true}}
```
## update_promo_code

**Change a promo code** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `PromoCodeWrite`

Change a promo code's expiry, percentage cap, minimum fare or usage limits, or reactivate a revoked code. Omitted fields stay unchanged; the code and discount value are fixed. Owners/admins only. Preview with dry_run: true, show every change to the human, then confirm the saved proposal with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `promo_code_id` | string (uuid) | yes |  | Promo code id from list_promo_codes. |
| `expires_at` | string (date-time) \| null | no |  | New future expiry, or null to never expire. |
| `max_discount_unit_amount` | integer \| null | no |  | New cap for a percentage code in minor units, or null for no cap. |
| `min_fare_unit_amount` | integer \| null | no |  |  |
| `total_usage_limit` | integer \| null | no |  | New total redemption limit, or null for unlimited. |
| `per_rider_usage_limit` | integer \| null | no |  | New per-rider limit, or null for unlimited. |
| `reactivate` | true | no |  | Reactivate a revoked code. Use disable_promo_code to revoke. |

Example:

```json
{"name":"update_promo_code","arguments":{"promo_code_id":"44444444-4444-4444-8444-444444444444","total_usage_limit":100,"dry_run":true}}
```
## disable_promo_code

**Disable a promo code** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `PromoCodeWrite`

Revoke a promo code so riders can no longer redeem it. Bookings that already used it keep their discount. Reactivate later with update_promo_code. Owners/admins only. Preview with dry_run: true, show every change to the human, then confirm the saved proposal with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `promo_code_id` | string (uuid) | yes |  | Promo code id from list_promo_codes. |

Example:

```json
{"name":"disable_promo_code","arguments":{"promo_code_id":"44444444-4444-4444-8444-444444444444","dry_run":true}}
```
## email_promo_code

**Email a promo code to riders** · personas: `fleet_admin, fleet_owner` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `PromoCodeEmailWrite`

Email an active promo code with a booking link to typed addresses and/or every fleet rider with an email on file. Addresses that already received the code or opted out of the fleet's promo emails are skipped; a daily fleet limit applies. Sends real email to customers. Owners/admins only. Preview with dry_run: true, show every change to the human, then confirm the saved proposal with identical arguments.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |
| `promo_code_id` | string (uuid) | yes |  | Promo code id from list_promo_codes. |
| `emails` | array of string (email) | no | `[]` | Addresses to send the code to (up to 200). |
| `include_fleet_riders` | boolean | no | `false` | Also send to every fleet rider with an email on file. |

Example:

```json
{"name":"email_promo_code","arguments":{"promo_code_id":"44444444-4444-4444-8444-444444444444","include_fleet_riders":true,"dry_run":true}}
```
