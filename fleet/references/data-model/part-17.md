# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## BookingSettingsWrite

Result of update_booking_settings: what changed and the booking settings after the call.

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
| `booking_settings` | object\|null |  | everyone | The booking settings after the call. Null only on a dry run for a fleet that has no booking settings yet; the real call creates them. |
| `booking_settings.fleet_id` | string |  | everyone | The fleet these settings belong to. |
| `booking_settings.availability` | array (optional) |  | everyone | Weekly booking hours in fleet timezone. Overnight windows are supported; omitted days normalize to open all day. Absent only in replayed results saved before availability was exposed. |
| `booking_settings.availability[].day` | enum |  | everyone | Day of the week in fleet timezone. Values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`. |
| `booking_settings.availability[].enabled` | boolean |  | everyone | Whether riders may book on this day. |
| `booking_settings.availability[].start_time` | string |  | everyone | Opening time, HH:mm in fleet timezone. |
| `booking_settings.availability[].end_time` | string |  | everyone | Closing time, HH:mm. Earlier than opening means overnight. |
| `booking_settings.dispatch_mode` | enum |  | everyone | How new bookings reach drivers: NONE (dispatcher assigns manually), ALL_ONLINE_DRIVERS (offered to every online driver), AUTO_DISPATCH (nearest available driver). Values: `NONE`, `ALL_ONLINE_DRIVERS`, `AUTO_DISPATCH`. |
| `booking_settings.payment_mode` | enum |  | everyone | pre_payment_required: riders add a card when they book; it is authorized before pickup and charged the final fare after the trip. payments_optional: no card at booking; riders pay the driver after the trip (cash, Tap to Pay, payment link) or online from their trip receipt. disabled: deprecated; merged into payments_optional and no longer stored. Values: `disabled`, `payments_optional`, `pre_payment_required`. |
| `booking_settings.min_lead_time_seconds` | number | seconds | everyone | Minimum notice between booking and pickup. |
| `booking_settings.time_slot_minutes` | number\|null | minutes | everyone | Granularity of hourly (time) bookings, or null when not set. |
| `booking_settings.minimum_duration_minutes` | number\|null | minutes | everyone | Minimum length of an hourly booking, or null. |
| `booking_settings.cancellation_fee_fraction` | number |  | everyone | Rider cancellation fee as a fraction of the fare (0-1) once the grace period has passed. |
| `booking_settings.cancellation_fee_minimum_unit_amount` | number | minor currency units | everyone | Minimum rider cancellation fee in the fleet currency's minor unit. |
| `booking_settings.cancellation_grace_period_seconds` | number | seconds | everyone | How long after booking a rider may cancel for free. |
| `booking_settings.driver_cancellation_allowed_reasons` | array |  | everyone | Reasons a driver may pick when cancelling an accepted booking. |
| `booking_settings.driver_cancellation_fee_mode` | enum |  | everyone | What happens to the cancellation fee when a driver cancels. Values: `none`, `standard_cancellation_fee`, `support_review`. |
| `booking_settings.driver_no_show_grace_period_seconds` | number | seconds | everyone | How long a driver waits at pickup before reporting a no-show. |
| `booking_settings.driver_post_pickup_cancellation_mode` | enum |  | everyone | Whether drivers may cancel after pickup and whether support must approve. Values: `disabled`, `driver_cancel`, `support_approval`. |
| `booking_settings.owner_booking_email_enabled` | boolean |  | everyone | Whether the fleet owner is emailed about each new booking. |
| `booking_settings.individual_passenger_capacity` | number |  | everyone | Default passenger capacity for bookings without a ride option. |
| `booking_settings.updated_at` | string\|null | ISO 8601 | everyone | When the settings last changed. |
## RideOptionDetail

A bookable ride option with its editable default fare (owners/admins).

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Ride option id. |
| `fleet_id` | string |  | everyone | The fleet offering this option. |
| `name` | string |  | everyone | Ride option name (e.g. "Sedan", "Van"). |
| `type` | enum |  | everyone | POINT_TO_POINT: upfront quote from A to B; TIME: hourly booking; METERED: priced by the meter. Values: `POINT_TO_POINT`, `TIME`, `METERED`. |
| `capacity` | number |  | everyone | Passenger capacity. |
| `service_class` | enum |  | everyone | Ride option type: fixes the icon, rider copy and what a vehicle must have. Values: `standard`, `xl`, `premium`, `premium_suv`, `van`, `accessible`, `pet_friendly`, `custom`. |
| `luggage_capacity` | number\|null |  | everyone | Bags the option is sold with, or null when not set. |
| `fare` | object\|null |  | everyone | The default fare (rate card) riders are quoted with, or null when none is attached. |
| `fare.display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `fare.currency_code` | string |  | everyone | ISO 4217 currency of the rates below. |
| `fare.base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `fare.minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `fare.distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `fare.minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `fare.wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `fare.metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `fare.fare_id` | string |  | everyone | Opaque fare id. |
| `fare.tax_rate` | number |  | everyone | Tax rate applied to the fare as a fraction (0.08 = 8%). |
| `fare.distance_rounding` | number\|null |  | everyone | Distance rounding granularity in miles or km, or null. |
| `fare.minute_rate_speed_threshold_kph` | number\|null |  | everyone | When set, minute_rate only accrues below this speed (km/h); null charges time continuously. |
| `fare.hidden_from_drivers` | boolean |  | everyone | True when drivers cannot pick this fare in the meter app. |
| `fare.description` | string\|null |  | everyone | Short description of when this fare applies, or null. |
## RideOptionWrite

Result of update_ride_option: what changed and the ride option after the call.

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
| `ride_option` | object |  | everyone | A bookable ride option with its editable default fare (owners/admins). |
| `ride_option.id` | string |  | everyone | Ride option id. |
| `ride_option.fleet_id` | string |  | everyone | The fleet offering this option. |
| `ride_option.name` | string |  | everyone | Ride option name (e.g. "Sedan", "Van"). |
| `ride_option.type` | enum |  | everyone | POINT_TO_POINT: upfront quote from A to B; TIME: hourly booking; METERED: priced by the meter. Values: `POINT_TO_POINT`, `TIME`, `METERED`. |
| `ride_option.capacity` | number |  | everyone | Passenger capacity. |
| `ride_option.service_class` | enum |  | everyone | Ride option type: fixes the icon, rider copy and what a vehicle must have. Values: `standard`, `xl`, `premium`, `premium_suv`, `van`, `accessible`, `pet_friendly`, `custom`. |
| `ride_option.luggage_capacity` | number\|null |  | everyone | Bags the option is sold with, or null when not set. |
| `ride_option.fare` | object\|null |  | everyone | The default fare (rate card) riders are quoted with, or null when none is attached. |
| `ride_option.fare.display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `ride_option.fare.currency_code` | string |  | everyone | ISO 4217 currency of the rates below. |
| `ride_option.fare.base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `ride_option.fare.minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `ride_option.fare.distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `ride_option.fare.minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `ride_option.fare.wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `ride_option.fare.metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `ride_option.fare.fare_id` | string |  | everyone | Opaque fare id. |
| `ride_option.fare.tax_rate` | number |  | everyone | Tax rate applied to the fare as a fraction (0.08 = 8%). |
| `ride_option.fare.distance_rounding` | number\|null |  | everyone | Distance rounding granularity in miles or km, or null. |
| `ride_option.fare.minute_rate_speed_threshold_kph` | number\|null |  | everyone | When set, minute_rate only accrues below this speed (km/h); null charges time continuously. |
| `ride_option.fare.hidden_from_drivers` | boolean |  | everyone | True when drivers cannot pick this fare in the meter app. |
| `ride_option.fare.description` | string\|null |  | everyone | Short description of when this fare applies, or null. |
## VehicleAssignmentWrite

Result of assign_vehicle: the vehicle with its (new) assigned_driver.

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
## MyProfile

The caller's own editable profile. Role, fleet, payout and verification data are not editable through this server.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Your profile id. |
| `first_name` | string\|null |  | everyone | Your first name. |
| `last_name` | string\|null |  | everyone | Your last name. |
| `display_name` | string\|null |  | everyone | First and last name combined, as other people see it. |
| `email` | string\|null |  | self | Your email (read-only here). |
| `phone` | string\|null |  | self | Your phone (read-only here). |
| `company_name` | string\|null |  | everyone | Business name printed on your receipts. |
| `preferred_navigation_provider` | enum |  | everyone | Navigation app the meter opens for directions. Values: `in_app`, `apple_maps`, `google_maps`, `waze`, `naver_maps`. |
| `hide_contact_on_receipt` | boolean |  | everyone | Hide your phone and email on rider receipts (Meter Pro). |
| `pass_credit_card_fees_to_customer` | boolean |  | everyone | Add the Meter Pay card fee to the rider total instead of absorbing it (Meter Pro). |
| `fleets` | array |  | everyone | Your fleet memberships (read-only here; roles are changed by fleet owners in the console). |
| `fleets[].fleet_id` | string |  | everyone | Fleet id. |
| `fleets[].role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
## MyProfileWrite

Result of update_my_profile: what changed and your profile after the call.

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
| `profile` | object |  | everyone | The caller's own editable profile. Role, fleet, payout and verification data are not editable through this server. |
| `profile.id` | string |  | everyone | Your profile id. |
| `profile.first_name` | string\|null |  | everyone | Your first name. |
| `profile.last_name` | string\|null |  | everyone | Your last name. |
| `profile.display_name` | string\|null |  | everyone | First and last name combined, as other people see it. |
| `profile.email` | string\|null |  | self | Your email (read-only here). |
| `profile.phone` | string\|null |  | self | Your phone (read-only here). |
| `profile.company_name` | string\|null |  | everyone | Business name printed on your receipts. |
| `profile.preferred_navigation_provider` | enum |  | everyone | Navigation app the meter opens for directions. Values: `in_app`, `apple_maps`, `google_maps`, `waze`, `naver_maps`. |
| `profile.hide_contact_on_receipt` | boolean |  | everyone | Hide your phone and email on rider receipts (Meter Pro). |
| `profile.pass_credit_card_fees_to_customer` | boolean |  | everyone | Add the Meter Pay card fee to the rider total instead of absorbing it (Meter Pro). |
| `profile.fleets` | array |  | everyone | Your fleet memberships (read-only here; roles are changed by fleet owners in the console). |
| `profile.fleets[].fleet_id` | string |  | everyone | Fleet id. |
| `profile.fleets[].role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
## DriverAvailability

The caller's weekly availability that riders see when booking a specific driver.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `member_id` | string |  | everyone | The driver (the caller). |
| `timezone` | string |  | everyone | IANA timezone the shift times are expressed in. |
| `days` | array |  | everyone | Seven entries, Monday (1) to Sunday (7). |
| `days[].day_of_week` | number |  | everyone | ISO weekday: 1 = Monday ... 7 = Sunday. |
| `days[].shifts` | array |  | everyone | Availability windows on that day, earliest first. Empty means unavailable. |
| `days[].shifts[].start_time` | string |  | everyone | Shift start as HH:MM (24-hour) in the schedule timezone. |
| `days[].shifts[].end_time` | string |  | everyone | Shift end as HH:MM (24-hour); must be after start_time. |
| `updated_at` | string\|null | ISO 8601 | everyone | When the schedule last changed, or null when never saved. |
## DriverAvailabilityWrite

Result of update_my_availability: what changed and the weekly schedule after the call.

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
| `availability` | object |  | everyone | The caller's weekly availability that riders see when booking a specific driver. |
| `availability.member_id` | string |  | everyone | The driver (the caller). |
| `availability.timezone` | string |  | everyone | IANA timezone the shift times are expressed in. |
| `availability.days` | array |  | everyone | Seven entries, Monday (1) to Sunday (7). |
| `availability.days[].day_of_week` | number |  | everyone | ISO weekday: 1 = Monday ... 7 = Sunday. |
| `availability.days[].shifts` | array |  | everyone | Availability windows on that day, earliest first. Empty means unavailable. |
| `availability.days[].shifts[].start_time` | string |  | everyone | Shift start as HH:MM (24-hour) in the schedule timezone. |
| `availability.days[].shifts[].end_time` | string |  | everyone | Shift end as HH:MM (24-hour); must be after start_time. |
| `availability.updated_at` | string\|null | ISO 8601 | everyone | When the schedule last changed, or null when never saved. |
## OnboardingChecklist

Result of get_onboarding_checklist: setup progress for a fleet with the tool or page that completes each step. Payment-provider ids are never included.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | The fleet. |
| `fleet_name` | string\|null |  | everyone | Fleet display name. |
| `booking_page_status` | enum |  | everyone | public_listed: bookable and listed in the rider app; unlisted_slug: bookable by link only (billing inactive); hidden_unavailable: riders cannot book yet. Values: `public_listed`, `unlisted_slug`, `hidden_unavailable`. |
| `booking_page_url` | string\|null |  | everyone | Public booking page to share with riders, or null until the fleet has a public link. |
| `done_count` | number |  | everyone | Items done. |
| `total_count` | number |  | everyone | Total items. |
| `required_remaining` | array |  | everyone | Ids of required items still open, in recommended order. |
| `items` | array |  | everyone | Checklist items in recommended order. |
| `items[].key` | enum |  | everyone | Stable identifier of the setup step. Values: `fleet_profile`, `brand_icon`, `service_area`, `ride_option_with_fare`, `booking_settings`, `vehicle`, `driver`, `payouts_connected`, `booking_link`, `first_booking`. |
| `items[].title` | string |  | everyone | Short human title of the step. |
| `items[].done` | boolean |  | everyone | True when the step is complete. |
| `items[].required` | boolean |  | everyone | True when riders cannot book until this step is done. |
| `items[].how_to` | string |  | everyone | What to do next: the MCP tool that completes the step when one exists, otherwise the web page. |
| `items[].tool` | string\|null |  | everyone | Name of the MCP tool that completes this step, or null when it needs the web console. |
| `items[].url` | string\|null |  | everyone | Absolute web URL where a human completes the step, or null. |
