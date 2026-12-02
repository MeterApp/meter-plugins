# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## OfficialRateImportWrite

Result of import_official_rate: the fleet fare copied from the tariff.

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
| `fare` | object\|null |  | everyone | The new fleet fare, or null on preview. |
| `fare.display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `fare.currency_code` | string\|null |  | everyone | Saved currency, or null when legacy data omitted it. Never inferred or backfilled by these reads. |
| `fare.base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `fare.minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `fare.distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `fare.minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `fare.wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `fare.metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `fare.id` | string |  | everyone | Fare id. |
| `fare.source` | enum |  | everyone | Custom fare or saved published tariff; published tariffs are read-only. Values: `custom`, `saved_official`. |
| `fare.has_advanced_pricing` | boolean |  | everyone | True when headline rates do not describe all pricing; inspect get_fare before quoting or changing rates. |
| `fare.hidden_from_drivers` | boolean |  | everyone | Whether this fleet fare is hidden from drivers. Hidden fares are admin-only. |
## KnownLocation

A fleet shortcut for a frequent pickup or drop-off place, offered first in booking address search.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Known location id. |
| `fleet_id` | string |  | everyone | Fleet that owns the location. |
| `abbreviation` | string |  | everyone | Short code dispatchers type, e.g. "JFK"; unique within the fleet. |
| `name` | string |  | everyone | Display name. |
| `address` | string |  | everyone | Street address. |
| `latitude` | number |  | everyone | Latitude in degrees. |
| `longitude` | number |  | everyone | Longitude in degrees. |
| `place_id` | string\|null |  | everyone | Map place id, or null. |
| `routing` | object\|null |  | everyone | Point trips are routed through instead (e.g. an airport ride-share lot), or null. |
| `routing.name` | string\|null |  | everyone | Routing point name. |
| `routing.latitude` | number |  | everyone | Latitude in degrees. |
| `routing.longitude` | number |  | everyone | Longitude in degrees. |
| `routing.place_id` | string\|null |  | everyone | Map place id, or null. |
| `updated_at` | string |  | everyone | ISO 8601 last change. |
## KnownLocationList

The fleet's known locations.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Locations by abbreviation. |
| `items[].id` | string |  | everyone | Known location id. |
| `items[].fleet_id` | string |  | everyone | Fleet that owns the location. |
| `items[].abbreviation` | string |  | everyone | Short code dispatchers type, e.g. "JFK"; unique within the fleet. |
| `items[].name` | string |  | everyone | Display name. |
| `items[].address` | string |  | everyone | Street address. |
| `items[].latitude` | number |  | everyone | Latitude in degrees. |
| `items[].longitude` | number |  | everyone | Longitude in degrees. |
| `items[].place_id` | string\|null |  | everyone | Map place id, or null. |
| `items[].routing` | object\|null |  | everyone | Point trips are routed through instead (e.g. an airport ride-share lot), or null. |
| `items[].routing.name` | string\|null |  | everyone | Routing point name. |
| `items[].routing.latitude` | number |  | everyone | Latitude in degrees. |
| `items[].routing.longitude` | number |  | everyone | Longitude in degrees. |
| `items[].routing.place_id` | string\|null |  | everyone | Map place id, or null. |
| `items[].updated_at` | string |  | everyone | ISO 8601 last change. |
## KnownLocationWrite

Result of a known location change: what changed and the saved location.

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
| `known_location` | object\|null |  | everyone | Saved location, or null after deletion. |
| `known_location.id` | string |  | everyone | Known location id. |
| `known_location.fleet_id` | string |  | everyone | Fleet that owns the location. |
| `known_location.abbreviation` | string |  | everyone | Short code dispatchers type, e.g. "JFK"; unique within the fleet. |
| `known_location.name` | string |  | everyone | Display name. |
| `known_location.address` | string |  | everyone | Street address. |
| `known_location.latitude` | number |  | everyone | Latitude in degrees. |
| `known_location.longitude` | number |  | everyone | Longitude in degrees. |
| `known_location.place_id` | string\|null |  | everyone | Map place id, or null. |
| `known_location.routing` | object\|null |  | everyone | Point trips are routed through instead (e.g. an airport ride-share lot), or null. |
| `known_location.routing.name` | string\|null |  | everyone | Routing point name. |
| `known_location.routing.latitude` | number |  | everyone | Latitude in degrees. |
| `known_location.routing.longitude` | number |  | everyone | Longitude in degrees. |
| `known_location.routing.place_id` | string\|null |  | everyone | Map place id, or null. |
| `known_location.updated_at` | string |  | everyone | ISO 8601 last change. |
## FleetIconCandidates

AI-generated app icon candidates for a fleet. Nothing changes until one is saved with update_fleet_settings.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `icons` | array |  | everyone | Generated icon candidates, shown to the user as images. |
| `icons[].option` | number |  | everyone | Option number the user sees under the image. |
| `icons[].icon_id` | string |  | everyone | Send as icon_id to update_fleet_settings to use this icon. |
## VehicleWrite

Result of create_vehicle: what changed and the vehicle after the call.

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
| `vehicle` | object |  | everyone | A fleet vehicle as listed by list_vehicles. |
| `vehicle.vehicle_id` | string |  | everyone | Opaque fleet vehicle id. |
| `vehicle.fleet_id` | string |  | everyone | Fleet the vehicle belongs to. |
| `vehicle.make` | string\|null |  | everyone | Manufacturer, e.g. "Toyota". |
| `vehicle.model` | string\|null |  | everyone | Model, e.g. "Camry". |
| `vehicle.year` | string\|null |  | everyone | Model year as a string, e.g. "2021". |
| `vehicle.license_plate` | string\|null |  | everyone | License plate as entered. |
| `vehicle.nickname` | string\|null |  | everyone | Optional nickname the fleet gave the vehicle. |
| `vehicle.color` | string\|null |  | everyone | Exterior color as entered. |
| `vehicle.created_at` | string | ISO 8601 | everyone | When the vehicle was added. |
| `vehicle.assigned_driver` | object\|null |  | owner, admin | Driver currently assigned to this vehicle, or null. Only resolved for fleet owners/admins; always null for drivers. |
| `vehicle.assigned_driver.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `vehicle.assigned_driver.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
## FleetMemberSettings

A fleet member's role and payout share, as changed by update_fleet_member.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `member_id` | string |  | everyone | Opaque member id (profile id). |
| `display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `driver_payout_fraction` | number\|null |  | everyone | Share of each fare paid to this driver as a fraction (0.7 = 70%), or null to use the fleet default. |
## FleetMemberSettingsWrite

Result of update_fleet_member: what changed and the member after the call.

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
| `member` | object |  | everyone | A fleet member's role and payout share, as changed by update_fleet_member. |
| `member.member_id` | string |  | everyone | Opaque member id (profile id). |
| `member.display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `member.role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `member.driver_payout_fraction` | number\|null |  | everyone | Share of each fare paid to this driver as a fraction (0.7 = 70%), or null to use the fleet default. |
## FleetMemberWrite

Result of add_fleet_driver: what changed and the new member.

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
| `member` | object |  | everyone | A fleet member as listed by list_fleet_members (owners/admins only). |
| `member.member_id` | string |  | everyone | Opaque member id (profile id). Use as `driver` in list_trips. |
| `member.display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `member.role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `member.joined_at` | string\|null | ISO 8601 | everyone | When the member joined the fleet. |
| `member.email` | string\|null |  | owner, admin | Member email. Visible to fleet owners/admins only. |
| `member.phone` | string\|null |  | owner, admin | Member phone (E.164). Visible to fleet owners/admins only. |
## FleetJoinLink

The fleet's driver invite: the join code and the link built from it. Owners/admins only.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet the invite adds drivers to. |
| `code` | string |  | everyone | Six-character join code a driver types in the Meter app (Fleet → Join). |
| `url` | string |  | everyone | Invite link to share; opening it signs the driver in (or up) and joins the fleet. |
## FleetJoinLinkWrite

Result of rotate_join_code: the new join code and invite link. The previous code and link no longer work.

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
| `invite` | object |  | everyone | The fleet's driver invite: the join code and the link built from it. Owners/admins only. |
| `invite.fleet_id` | string |  | everyone | Fleet the invite adds drivers to. |
| `invite.code` | string |  | everyone | Six-character join code a driver types in the Meter app (Fleet → Join). |
| `invite.url` | string |  | everyone | Invite link to share; opening it signs the driver in (or up) and joins the fleet. |
## MembershipEvent

One entry of a fleet's membership history (joins, departures, role and payout changes).

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `event_id` | string |  | everyone | Opaque event id. |
| `event_type` | enum |  | everyone | joined, left (removed or left on their own; see reason), role_changed or payout_fraction_changed. Values: `joined`, `left`, `role_changed`, `payout_fraction_changed`. |
| `occurred_at` | string | ISO 8601 | everyone | When it happened. |
| `member` | object |  | everyone | The member the event is about (may no longer be in the fleet). |
| `member.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `member.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `actor` | object\|null |  | everyone | Who made the change, or null when it was automatic or unknown. |
| `actor.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `actor.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `previous_role` | enum\|null |  | everyone | Role before the event, or null. Values: `owner`, `admin`, `driver`. |
| `new_role` | enum\|null |  | everyone | Role after the event, or null. Values: `owner`, `admin`, `driver`. |
| `reason` | enum\|null |  | everyone | For left events: whether the member left or an owner/admin removed them. Values: `voluntary_leave`, `removed_by_admin`. |
| `previous_payout_fraction` | number\|null | fraction | everyone | For payout_fraction_changed: the share before (0.7 = 70%), or null for the fleet default. |
| `new_payout_fraction` | number\|null | fraction | everyone | For payout_fraction_changed: the share after (0.7 = 70%), or null for the fleet default. |
## MembershipEventPage

A page of membership history, newest first.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].event_id` | string |  | everyone | Opaque event id. |
| `items[].event_type` | enum |  | everyone | joined, left (removed or left on their own; see reason), role_changed or payout_fraction_changed. Values: `joined`, `left`, `role_changed`, `payout_fraction_changed`. |
| `items[].occurred_at` | string | ISO 8601 | everyone | When it happened. |
| `items[].member` | object |  | everyone | The member the event is about (may no longer be in the fleet). |
| `items[].member.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `items[].member.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `items[].actor` | object\|null |  | everyone | Who made the change, or null when it was automatic or unknown. |
| `items[].actor.id` | string |  | everyone | Opaque member id (a profile id). Use it as `driver` in list_trips or to match list_fleet_members. |
| `items[].actor.display_name` | string\|null |  | everyone | Display name (first and last name). Null when the person has not set a name. |
| `items[].previous_role` | enum\|null |  | everyone | Role before the event, or null. Values: `owner`, `admin`, `driver`. |
| `items[].new_role` | enum\|null |  | everyone | Role after the event, or null. Values: `owner`, `admin`, `driver`. |
| `items[].reason` | enum\|null |  | everyone | For left events: whether the member left or an owner/admin removed them. Values: `voluntary_leave`, `removed_by_admin`. |
| `items[].previous_payout_fraction` | number\|null | fraction | everyone | For payout_fraction_changed: the share before (0.7 = 70%), or null for the fleet default. |
| `items[].new_payout_fraction` | number\|null | fraction | everyone | For payout_fraction_changed: the share after (0.7 = 70%), or null for the fleet default. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## MemberDocuments

A fleet member's document review status. Never includes document images, tax ids or license numbers.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `member_id` | string |  | everyone | Opaque member id (profile id). |
| `display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `submitted` | boolean |  | everyone | False when the member has never submitted any documents. |
| `documents` | array |  | everyone | One entry per document type, in license, insurance, registration, vehicle_photo order. |
| `documents[].type` | enum |  | everyone | license (driver's license), insurance, registration or vehicle_photo. Values: `license`, `insurance`, `registration`, `vehicle_photo`. |
| `documents[].uploaded` | boolean |  | everyone | True when at least one photo of the document was uploaded. |
| `documents[].photo_count` | number |  | everyone | How many photos were uploaded. The photos themselves are only viewable in the console. |
| `documents[].verified` | boolean |  | everyone | True when an owner or admin approved the document. |
| `documents[].expires_on` | string\|null |  | everyone | Expiry date (YYYY-MM-DD) as entered, or null (vehicle photos have none). |
| `documents[].expired` | boolean |  | everyone | True when expires_on is before today (UTC). |
## MemberDocumentsPage

Document review status for a page of fleet members.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].member_id` | string |  | everyone | Opaque member id (profile id). |
| `items[].display_name` | string\|null |  | everyone | Display name, or null if not set. |
| `items[].role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `items[].submitted` | boolean |  | everyone | False when the member has never submitted any documents. |
| `items[].documents` | array |  | everyone | One entry per document type, in license, insurance, registration, vehicle_photo order. |
| `items[].documents[].type` | enum |  | everyone | license (driver's license), insurance, registration or vehicle_photo. Values: `license`, `insurance`, `registration`, `vehicle_photo`. |
| `items[].documents[].uploaded` | boolean |  | everyone | True when at least one photo of the document was uploaded. |
| `items[].documents[].photo_count` | number |  | everyone | How many photos were uploaded. The photos themselves are only viewable in the console. |
| `items[].documents[].verified` | boolean |  | everyone | True when an owner or admin approved the document. |
| `items[].documents[].expires_on` | string\|null |  | everyone | Expiry date (YYYY-MM-DD) as entered, or null (vehicle photos have none). |
| `items[].documents[].expired` | boolean |  | everyone | True when expires_on is before today (UTC). |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
