# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## ZoneBoundary

A service zone boundary found from a plain-language description, ready to save as a zone.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `boundary_id` | string\|null |  | everyone | Send to save_service_zone to save this boundary; null when rejected. |
| `status` | enum |  | everyone | accepted: the boundary was mapped and validated. rejected: it could not be mapped safely; reason says why. Values: `accepted`, `rejected`. |
| `name` | string |  | everyone | Short name of the area that was mapped. |
| `area_km2` | number |  | everyone | Land area of the boundary in square kilometres. |
| `reason` | string |  | everyone | Why the boundary was accepted or rejected. |
| `parts` | array |  | everyone | Official places the boundary was built from. |
| `parts[].name` | string |  | everyone | Place this part of the area comes from. |
| `parts[].role` | enum |  | everyone | Whether the place is added to or cut out of the area. Values: `include`, `exclude`. |
| `unresolved` | array |  | everyone | Parts of the description that could not be mapped. |
## ServiceZone

A saved fleet service zone. Geometry is not exposed.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `zone_id` | number |  | everyone | Zone id, unique within Meter. |
| `fleet_id` | string |  | everyone | Fleet that owns this zone. |
| `name` | string |  | everyone | Zone name, e.g. "Manhattan" or "Airport". |
| `area_km2` | number |  | everyone | Land area of the zone in square kilometres. |
## ServiceZoneWrite

Result of save_service_zone: what changed and the saved zone.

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
| `zone` | object\|null |  | everyone | The saved zone; null on a preview that adds a new zone. |
| `zone.zone_id` | number |  | everyone | Zone id, unique within Meter. |
| `zone.fleet_id` | string |  | everyone | Fleet that owns this zone. |
| `zone.name` | string |  | everyone | Zone name, e.g. "Manhattan" or "Airport". |
| `zone.area_km2` | number |  | everyone | Land area of the zone in square kilometres. |
## ServiceZoneList

The fleet's service zones.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Every zone of the fleet, by name. |
| `items[].zone_id` | number |  | everyone | Zone id, unique within Meter. |
| `items[].fleet_id` | string |  | everyone | Fleet that owns this zone. |
| `items[].name` | string |  | everyone | Zone name, e.g. "Manhattan" or "Airport". |
| `items[].area_km2` | number |  | everyone | Land area of the zone in square kilometres. |
## ZoneFaresWrite

Result of set_zone_fares: what changed and the resulting mappings.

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
| `zone_fares` | object\|null |  | everyone | Saved mappings, or null on preview. |
| `zone_fares.saved` | array |  | everyone | Mappings that now exist for the requested pairs. |
| `zone_fares.saved[].id` | string |  | everyone | Meter record identifier. |
| `zone_fares.saved[].fleet_id` | string |  | everyone | Fleet that owns this record. |
| `zone_fares.saved[].start_zone_id` | number |  | everyone | Pickup zone identifier. |
| `zone_fares.saved[].end_zone_id` | number\|null |  | everyone | Destination zone identifier; null matches any destination. |
| `zone_fares.saved[].ride_option_id` | string\|null |  | everyone | Ride option identifier; null is the default mapping. |
| `zone_fares.saved[].fare_id` | string |  | everyone | Selected existing fare; read get_fare for pricing and currency. |
| `zone_fares.removed` | number |  | everyone | Requested pairs whose mapping was removed. |
## PromoCode

A fleet booking promo code with its limits and usage. Amounts are integer minor currency units.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Promo code id. |
| `code` | string |  | everyone | The code riders enter at booking, stored uppercase. Fixed once created. |
| `status` | enum |  | everyone | active: may be redeemed while unexpired; revoked: disabled by the fleet. Values: `active`, `revoked`. |
| `is_redeemable` | boolean |  | everyone | True when active and unexpired: riders can redeem it now, usage limits aside. |
| `discount_type` | enum |  | everyone | fixed: a set amount off; percentage: a share of the fare off. Values: `fixed`, `percentage`. |
| `discount_percentage` | number\|null | percent | everyone | Percentage off for percentage codes, e.g. 15 means 15%; null for fixed codes. |
| `discount_unit_amount` | number\|null | minor currency units | everyone | Amount off for fixed codes; null for percentage codes. |
| `max_discount_unit_amount` | number\|null | minor currency units | everyone | Cap on a percentage discount, or null for no cap. |
| `min_fare_unit_amount` | number\|null | minor currency units | everyone | Minimum fare the code applies to, or null for any fare. |
| `currency_code` | string\|null |  | everyone | ISO 4217 currency of every amount on this code; null when it has no amounts. |
| `expires_at` | string\|null |  | everyone | ISO 8601 expiry, or null when it never expires. |
| `total_usage_limit` | number\|null |  | everyone | Maximum redemptions across all riders, or null for unlimited. |
| `per_rider_usage_limit` | number\|null |  | everyone | Maximum redemptions per rider, or null for unlimited. |
| `redemption_count` | number |  | everyone | Bookings that redeemed the code so far. |
| `total_discount_unit_amount` | number | minor currency units | everyone | Total discount given through the code so far. |
| `emailed_count` | number |  | everyone | Riders the code was emailed to from Meter. |
| `created_at` | string |  | everyone | ISO 8601 creation time. |
| `revoked_at` | string\|null |  | everyone | ISO 8601 time the code was disabled, or null. |
## PromoCodeList

The fleet's promo codes.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Promo codes, newest first. |
| `items[].id` | string |  | everyone | Promo code id. |
| `items[].code` | string |  | everyone | The code riders enter at booking, stored uppercase. Fixed once created. |
| `items[].status` | enum |  | everyone | active: may be redeemed while unexpired; revoked: disabled by the fleet. Values: `active`, `revoked`. |
| `items[].is_redeemable` | boolean |  | everyone | True when active and unexpired: riders can redeem it now, usage limits aside. |
| `items[].discount_type` | enum |  | everyone | fixed: a set amount off; percentage: a share of the fare off. Values: `fixed`, `percentage`. |
| `items[].discount_percentage` | number\|null | percent | everyone | Percentage off for percentage codes, e.g. 15 means 15%; null for fixed codes. |
| `items[].discount_unit_amount` | number\|null | minor currency units | everyone | Amount off for fixed codes; null for percentage codes. |
| `items[].max_discount_unit_amount` | number\|null | minor currency units | everyone | Cap on a percentage discount, or null for no cap. |
| `items[].min_fare_unit_amount` | number\|null | minor currency units | everyone | Minimum fare the code applies to, or null for any fare. |
| `items[].currency_code` | string\|null |  | everyone | ISO 4217 currency of every amount on this code; null when it has no amounts. |
| `items[].expires_at` | string\|null |  | everyone | ISO 8601 expiry, or null when it never expires. |
| `items[].total_usage_limit` | number\|null |  | everyone | Maximum redemptions across all riders, or null for unlimited. |
| `items[].per_rider_usage_limit` | number\|null |  | everyone | Maximum redemptions per rider, or null for unlimited. |
| `items[].redemption_count` | number |  | everyone | Bookings that redeemed the code so far. |
| `items[].total_discount_unit_amount` | number | minor currency units | everyone | Total discount given through the code so far. |
| `items[].emailed_count` | number |  | everyone | Riders the code was emailed to from Meter. |
| `items[].created_at` | string |  | everyone | ISO 8601 creation time. |
| `items[].revoked_at` | string\|null |  | everyone | ISO 8601 time the code was disabled, or null. |
## PromoCodeWrite

Result of a promo code change: what changed and the saved code.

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
| `promo_code` | object\|null |  | everyone | Saved promo code, or null on a create preview. |
| `promo_code.id` | string |  | everyone | Promo code id. |
| `promo_code.code` | string |  | everyone | The code riders enter at booking, stored uppercase. Fixed once created. |
| `promo_code.status` | enum |  | everyone | active: may be redeemed while unexpired; revoked: disabled by the fleet. Values: `active`, `revoked`. |
| `promo_code.is_redeemable` | boolean |  | everyone | True when active and unexpired: riders can redeem it now, usage limits aside. |
| `promo_code.discount_type` | enum |  | everyone | fixed: a set amount off; percentage: a share of the fare off. Values: `fixed`, `percentage`. |
| `promo_code.discount_percentage` | number\|null | percent | everyone | Percentage off for percentage codes, e.g. 15 means 15%; null for fixed codes. |
| `promo_code.discount_unit_amount` | number\|null | minor currency units | everyone | Amount off for fixed codes; null for percentage codes. |
| `promo_code.max_discount_unit_amount` | number\|null | minor currency units | everyone | Cap on a percentage discount, or null for no cap. |
| `promo_code.min_fare_unit_amount` | number\|null | minor currency units | everyone | Minimum fare the code applies to, or null for any fare. |
| `promo_code.currency_code` | string\|null |  | everyone | ISO 4217 currency of every amount on this code; null when it has no amounts. |
| `promo_code.expires_at` | string\|null |  | everyone | ISO 8601 expiry, or null when it never expires. |
| `promo_code.total_usage_limit` | number\|null |  | everyone | Maximum redemptions across all riders, or null for unlimited. |
| `promo_code.per_rider_usage_limit` | number\|null |  | everyone | Maximum redemptions per rider, or null for unlimited. |
| `promo_code.redemption_count` | number |  | everyone | Bookings that redeemed the code so far. |
| `promo_code.total_discount_unit_amount` | number | minor currency units | everyone | Total discount given through the code so far. |
| `promo_code.emailed_count` | number |  | everyone | Riders the code was emailed to from Meter. |
| `promo_code.created_at` | string |  | everyone | ISO 8601 creation time. |
| `promo_code.revoked_at` | string\|null |  | everyone | ISO 8601 time the code was disabled, or null. |
## PromoCodeEmailWrite

Result of email_promo_code: the planned recipients and, once confirmed, the send counts.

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
| `email` | object\|null |  | everyone | Send outcome, or null on preview. |
| `email.promo_code_id` | string |  | everyone | Promo code that was emailed. |
| `email.code` | string |  | everyone | The code that was emailed. |
| `email.recipients` | number |  | everyone | Distinct addresses the send was addressed to. |
| `email.sent` | number |  | everyone | Emails accepted by the email provider. |
| `email.already_sent` | number |  | everyone | Addresses skipped because they already received this code. |
| `email.opted_out` | number |  | everyone | Addresses skipped because they opted out of this fleet's promo emails. |
| `email.suppressed` | number |  | everyone | Addresses skipped because email to them is suppressed (bounce, complaint, unsubscribe). |
| `email.failed` | number |  | everyone | Sends that failed. |
## DynamicPricing

Fleet dynamic pricing: how each ride option's final fare settles against the booking quote.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet id. |
| `meter_pay_ready` | boolean |  | everyone | Whether the fleet has a Meter Pay account; policies cannot be saved without one (get_meter_pay_status). |
| `ride_options` | array |  | everyone | Every ride option with its effective settlement policy. |
| `ride_options[].ride_option_id` | string |  | everyone | Ride option id. |
| `ride_options[].name` | string |  | everyone | Ride option name. |
| `ride_options[].type` | enum |  | everyone | Booking type. Point-to-point always settles at the fixed quote. Values: `POINT_TO_POINT`, `TIME`, `METERED`. |
| `ride_options[].allowed_settlement_modes` | array |  | everyone | Modes this ride option may use: fixed_quote always; metered_actuals for METERED; time_minimum_plus_overtime for TIME. |
| `ride_options[].settlement_mode` | enum |  | everyone | fixed_quote: the rider pays the quoted price. metered_actuals: the final fare follows the meter. time_minimum_plus_overtime: the booked time is a minimum and overtime is added. Values: `fixed_quote`, `metered_actuals`, `time_minimum_plus_overtime`. |
| `ride_options[].enabled` | boolean |  | everyone | Whether a variable (metered or overtime) final fare applies; false for fixed_quote. |
| `ride_options[].auto_apply_enabled` | boolean |  | everyone | Whether a variable difference within the system cap is charged automatically; otherwise the rider approves it. |
| `ride_options[].grace_seconds` | number | seconds | everyone | Extra time before overtime or metered differences count. |
| `ride_options[].rounding_increment_seconds` | number | seconds | everyone | Increment billed time is rounded up to. |
| `ride_options[].source` | enum |  | everyone | saved: this ride option's own policy; fleet_default: inherited from the fleet-wide policy; default: Meter's default, nothing saved. Values: `saved`, `fleet_default`, `default`. |
| `ride_options[].version` | number\|null |  | everyone | Saved policy version, or null when nothing is saved for this ride option. |
## DynamicPricingWrite

Result of update_dynamic_pricing: what changed and every ride option's policy.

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
| `dynamic_pricing` | object |  | everyone | Fleet dynamic pricing: how each ride option's final fare settles against the booking quote. |
| `dynamic_pricing.fleet_id` | string |  | everyone | Fleet id. |
| `dynamic_pricing.meter_pay_ready` | boolean |  | everyone | Whether the fleet has a Meter Pay account; policies cannot be saved without one (get_meter_pay_status). |
| `dynamic_pricing.ride_options` | array |  | everyone | Every ride option with its effective settlement policy. |
| `dynamic_pricing.ride_options[].ride_option_id` | string |  | everyone | Ride option id. |
| `dynamic_pricing.ride_options[].name` | string |  | everyone | Ride option name. |
| `dynamic_pricing.ride_options[].type` | enum |  | everyone | Booking type. Point-to-point always settles at the fixed quote. Values: `POINT_TO_POINT`, `TIME`, `METERED`. |
| `dynamic_pricing.ride_options[].allowed_settlement_modes` | array |  | everyone | Modes this ride option may use: fixed_quote always; metered_actuals for METERED; time_minimum_plus_overtime for TIME. |
| `dynamic_pricing.ride_options[].settlement_mode` | enum |  | everyone | fixed_quote: the rider pays the quoted price. metered_actuals: the final fare follows the meter. time_minimum_plus_overtime: the booked time is a minimum and overtime is added. Values: `fixed_quote`, `metered_actuals`, `time_minimum_plus_overtime`. |
| `dynamic_pricing.ride_options[].enabled` | boolean |  | everyone | Whether a variable (metered or overtime) final fare applies; false for fixed_quote. |
| `dynamic_pricing.ride_options[].auto_apply_enabled` | boolean |  | everyone | Whether a variable difference within the system cap is charged automatically; otherwise the rider approves it. |
| `dynamic_pricing.ride_options[].grace_seconds` | number | seconds | everyone | Extra time before overtime or metered differences count. |
| `dynamic_pricing.ride_options[].rounding_increment_seconds` | number | seconds | everyone | Increment billed time is rounded up to. |
| `dynamic_pricing.ride_options[].source` | enum |  | everyone | saved: this ride option's own policy; fleet_default: inherited from the fleet-wide policy; default: Meter's default, nothing saved. Values: `saved`, `fleet_default`, `default`. |
| `dynamic_pricing.ride_options[].version` | number\|null |  | everyone | Saved policy version, or null when nothing is saved for this ride option. |
## OfficialRateList

Official taxi tariffs in the fleet's country.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `country_code` | string\|null |  | everyone | Fleet country searched, or null when the fleet has no country. |
| `items` | array |  | everyone | Up to 20 tariffs, importable first. |
| `items[].id` | string |  | everyone | Official rate id for import_official_rate. |
| `items[].display_name` | string |  | everyone | Tariff name. |
| `items[].city_name` | string |  | everyone | City or jurisdiction the tariff applies in. |
| `items[].state_code` | string |  | everyone | State or region code. |
| `items[].country_code` | string |  | everyone | ISO 3166-1 alpha-2 country. |
| `items[].source_url` | string\|null |  | everyone | Regulator page the tariff was published on, or null. |
| `items[].support_level` | string |  | everyone | How completely Meter can price the tariff (e.g. live_meter_capable, estimate_capable). |
| `items[].is_importable` | boolean |  | everyone | Whether the tariff is an exactly published, supported tariff the fleet can import. |
| `items[].unsupported_reason` | string\|null |  | everyone | Why the tariff cannot be imported, or null. |
| `items[].imported_fare_id` | string\|null |  | everyone | This fleet's newest fare imported from the tariff, or null. |
| `items[].fare` | object\|null |  | everyone | Headline rates, or null when the saved tariff has no currency. Advanced pricing is not described here. |
| `items[].fare.display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `items[].fare.currency_code` | string |  | everyone | ISO 4217 currency of the rates below. |
| `items[].fare.base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `items[].fare.minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `items[].fare.distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `items[].fare.minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `items[].fare.wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `items[].fare.metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `items[].has_advanced_pricing` | boolean |  | everyone | True when headline rates do not describe all pricing (fees, tiers or a fare model). |
