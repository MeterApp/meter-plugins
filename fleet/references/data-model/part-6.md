# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## FareRead

Strict full supported fare pricing; preserves saved currency precision.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `currency_code` | string\|null |  | everyone | Saved currency, or null when legacy data omitted it. Never inferred or backfilled by these reads. |
| `base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `id` | string |  | everyone | Fare id. |
| `source` | enum |  | everyone | Custom fare or saved published tariff; published tariffs are read-only. Values: `custom`, `saved_official`. |
| `has_advanced_pricing` | boolean |  | everyone | True when headline rates do not describe all pricing; inspect get_fare before quoting or changing rates. |
| `hidden_from_drivers` | boolean |  | everyone | Whether this fleet fare is hidden from drivers. Hidden fares are admin-only. |
| `tax_rate` | number | percentage points | everyone | Tax percentage points as stored, e.g. 8 means eight percent. |
| `distance_rounding` | number\|null |  | everyone | Legacy distance-rounding increment in the fare distance unit. |
| `minute_rate_speed_threshold_kph` | number\|null | km/h | everyone | Legacy speed threshold for time charging, in kilometers per hour. |
| `distance_tiers` | array\|null |  | everyone | Complete supported legacy distance tiers, or null. |
| `distance_tiers[].threshold` | number |  | everyone | Distance threshold in miles or kilometers according to metric. |
| `distance_tiers[].rate` | number | major currency units per mile or km | everyone | Major currency units per distance unit. |
| `fees` | array\|null |  | everyone | Complete supported legacy fees without internal identifiers. |
| `fees[].name` | string |  | everyone | Human fee name. |
| `fees[].currency` | string |  | everyone | Fee currency as stored; do not combine different currencies. |
| `fees[].unitAmount` | number | minor currency units | everyone | Fee amount in minor currency units. |
| `fees[].optional` | boolean\|null |  | everyone | Whether driver choice is required; null preserves legacy unspecified state. |
| `fare_model` | object\|null |  | everyone | Complete supported canonical pricing. Amount fields ending minor are integer minor currency units. Semantic rule/tariff identifiers are retained for cross-references; source provenance is excluded. |
| `fare_model.schema_version` | enum |  | everyone | Canonical pricing schema version. Values: `1`. |
| `fare_model.fare_kind` | enum |  | everyone | Metered fare pricing model. Values: `metered`. |
| `fare_model.source_semantics` | enum |  | everyone | Regulatory meaning of the saved tariff, independent of source ownership or provenance. Values: `exact_published_tariff`, `official_maximum`, `regulated_range`, `fixed_route_override`, `negotiated_optional`, `source_only`, `unsupported`. |
| `fare_model.calculation_profile` | enum (optional) |  | everyone | Compatibility calculation rules for this saved model. Values: `legacy_scalar_parity_v1`. |
| `fare_model.currency_code` | string |  | everyone | ISO 4217 currency; canonical money amounts use its minor unit. |
| `fare_model.unit_system` | enum |  | everyone | Display distance unit system; explicit meter and second fields retain their stated units. Values: `metric`, `imperial`. |
| `fare_model.timezone` | string |  | everyone | IANA timezone for local tariff schedules. |
| `fare_model.tax_mode` | enum |  | everyone | Whether prices include tax, exclude tax, or have no tax. Values: `included`, `excluded`, `none`. |
| `fare_model.rounding` | object (optional) |  | everyone | Explicit monetary rounding policy. |
| `fare_model.rounding.stage` | enum |  | everyone | Pricing stage at which monetary rounding applies. Values: `none`, `meter`, `line_item`, `tax`, `total`. |
| `fare_model.rounding.increment_minor` | number (optional) |  | everyone | Rounding quantum in integer minor currency units. |
| `fare_model.rounding.mode` | enum |  | everyone | Direction of monetary rounding: nearest, up, or down. Values: `nearest`, `up`, `down`. |
| `fare_model.tariffs` | array |  | everyone | Complete bounded set of pricing tariffs. |
| `fare_model.tariffs[].tariff_id` | string |  | everyone | Semantic tariff identifier used within the model; not a provider or database identifier. |
| `fare_model.tariffs[].display_name` | string (optional) |  | everyone | Human-readable pricing label. |
| `fare_model.tariffs[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare_model.tariffs[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare_model.tariffs[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare_model.tariffs[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare_model.tariffs[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare_model.tariffs[].activation_conditions` | object (optional) |  | everyone | Service and pickup conditions that select this tariff. |
| `fare_model.tariffs[].activation_conditions.service_class` | enum |  | everyone | Service class required for tariff activation. Values: `standard`, `airport`, `wheelchair`, `premium`, `van`, `motorcycle`, `auto_rickshaw`, `jurisdiction_specific`. |
| `fare_model.tariffs[].activation_conditions.pickup_location_tags` | array |  | everyone | Pickup categories applicable to the tariff or rule. |
| `fare_model.tariffs[].meter_logic` | object\|object |  | everyone | Complete typed meter calculation: continuous components or whichever-first pulses. |
| `fare_model.tariffs[].minimum_fare_minor` | number (optional) |  | everyone | Minimum charge in integer minor currency units. |
| `fare_model.booking_rules` | array |  | everyone | Fixed booking-channel charges and their optional schedules. |
| `fare_model.booking_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare_model.booking_rules[].channel` | enum |  | everyone | Booking channel to which the charge applies. Values: `street_hail`, `dispatch`, `phone`, `app`, `web`, `stand`, `airport_queue`. |
| `fare_model.booking_rules[].amount_minor` | number |  | everyone | Charge in integer minor currency units. |
| `fare_model.booking_rules[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare_model.booking_rules[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare_model.booking_rules[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare_model.booking_rules[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare_model.booking_rules[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare_model.additive_rules` | array |  | everyone | Conditional fixed or percentage pricing additions. |
| `fare_model.additive_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare_model.additive_rules[].type` | enum |  | everyone | Category of conditional pricing addition. Values: `booking`, `dispatch`, `passenger`, `luggage`, `vehicle_class`, `airport_pickup`, `port_pickup`, `station_pickup`, `night`, `peak`, `holiday`, `jurisdiction_specific`. |
| `fare_model.additive_rules[].amount` | object\|object |  | everyone | Fixed minor-unit amount or percentage with an explicit calculation base. |
| `fare_model.additive_rules[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare_model.additive_rules[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare_model.additive_rules[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare_model.additive_rules[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare_model.additive_rules[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare_model.additive_rules[].service_classes` | array (optional) |  | everyone | Service classes to which this rule applies. |
| `fare_model.additive_rules[].pickup_location_tags` | array (optional) |  | everyone | Pickup categories applicable to the tariff or rule. |
| `fare_model.passthrough_rules` | array |  | everyone | Rules for passing actual, manual, or estimated costs to the rider. |
| `fare_model.passthrough_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare_model.passthrough_rules[].type` | enum |  | everyone | Category of passthrough cost. Values: `toll`, `parking`, `ferry`, `airport_fee`, `manual_extra`, `jurisdiction_specific`. |
| `fare_model.passthrough_rules[].mode` | enum |  | everyone | Whether the passthrough cost is actual, manually entered, or estimated. Values: `actual`, `manual`, `estimated`. |
| `fare_model.passthrough_rules[].taxable` | boolean |  | everyone | Whether this passthrough cost is taxable. |
| `fare_model.passthrough_rules[].display_name` | string (optional) |  | everyone | Human-readable pricing label. |
| `fare_model.passthrough_rules[].default_amount_minor` | number (optional) |  | everyone | Default cost in integer minor currency units. |
| `fare_model.passthrough_rules[].application` | enum (optional) |  | everyone | Whether the passthrough charge is required or optional. Values: `required`, `optional`. |
| `fare_model.capabilities` | object (optional) |  | everyone | Saved model support and client/entitlement requirements. |
| `fare_model.capabilities.support_level` | enum |  | everyone | Supported calculation level for the saved pricing model. Values: `legacy_scalar`, `source_only`, `estimate_capable`, `live_meter_capable`, `unsupported`. |
| `fare_model.capabilities.required_client_capabilities` | array |  | everyone | Capabilities a client must support before using this model. |
| `fare_model.capabilities.entitlement_requirements` | object (optional) |  | everyone | Paid access requirements for authoring or personal live use. |
| `fare_model.capabilities.entitlement_requirements.advanced_authoring` | array |  | everyone | Entitlements required to author advanced pricing. |
| `fare_model.capabilities.entitlement_requirements.personal_live_use` | array |  | everyone | Entitlements required for personal live metering. |
| `fare_model.capabilities.unsupported_reason` | string (optional) |  | everyone | Reason this saved model is not supported, when present. |
| `pricing_status` | enum |  | everyone | Unsupported legacy pricing is not silently treated as complete; see limitations. Values: `supported`, `unsupported_legacy`. |
| `limitations` | array |  | everyone | Concrete unsupported saved fields. Do not quote a complete price when nonempty. |
## TripAdjustmentWrite

Preview or confirmed trip adjustment. Amounts are in the currency's smallest unit; cash-paid is bookkeeping.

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
| `trip_adjustment` | object\|null |  | everyone | Current finite receipt in preview or frozen confirmed command proof. |
| `trip_adjustment.trip_id` | string |  | everyone | Trip identifier for the confirmed adjustment. |
| `trip_adjustment.currency` | string |  | everyone | Exact receipt currency; determines the minor-unit exponent. |
| `trip_adjustment.previous_total_minor` | number | minor currency units | everyone | Active receipt total before this command, in minor units. |
| `trip_adjustment.total_minor` | number | minor currency units | everyone | Confirmed active total, or confirmed cash amount, in minor units. |
| `trip_adjustment.fee_id` | string\|null |  | everyone | Added or removed saved fee identifier; null for other changes. |
| `trip_adjustment.discount_id` | string\|null |  | everyone | Added or removed saved discount identifier; null for other changes. |
| `trip_adjustment.is_paid` | boolean |  | everyone | Whether this command recorded the trip as paid. |
| `trip_adjustment.payment_method` | enum\|null |  | everyone | Cash when this command recorded cash received; otherwise null. Values: `cash`. |
## FareWrite

Preview or confirmed custom fare. Deleted fares return null; stored pricing is never inferred from an audit log.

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
| `fare` | object\|null |  | everyone | Strict full supported fare pricing; preserves saved currency precision. |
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
| `fare.tax_rate` | number | percentage points | everyone | Tax percentage points as stored, e.g. 8 means eight percent. |
| `fare.distance_rounding` | number\|null |  | everyone | Legacy distance-rounding increment in the fare distance unit. |
| `fare.minute_rate_speed_threshold_kph` | number\|null | km/h | everyone | Legacy speed threshold for time charging, in kilometers per hour. |
| `fare.distance_tiers` | array\|null |  | everyone | Complete supported legacy distance tiers, or null. |
| `fare.distance_tiers[].threshold` | number |  | everyone | Distance threshold in miles or kilometers according to metric. |
| `fare.distance_tiers[].rate` | number | major currency units per mile or km | everyone | Major currency units per distance unit. |
| `fare.fees` | array\|null |  | everyone | Complete supported legacy fees without internal identifiers. |
| `fare.fees[].name` | string |  | everyone | Human fee name. |
| `fare.fees[].currency` | string |  | everyone | Fee currency as stored; do not combine different currencies. |
| `fare.fees[].unitAmount` | number | minor currency units | everyone | Fee amount in minor currency units. |
| `fare.fees[].optional` | boolean\|null |  | everyone | Whether driver choice is required; null preserves legacy unspecified state. |
| `fare.fare_model` | object\|null |  | everyone | Complete supported canonical pricing. Amount fields ending minor are integer minor currency units. Semantic rule/tariff identifiers are retained for cross-references; source provenance is excluded. |
| `fare.fare_model.schema_version` | enum |  | everyone | Canonical pricing schema version. Values: `1`. |
| `fare.fare_model.fare_kind` | enum |  | everyone | Metered fare pricing model. Values: `metered`. |
| `fare.fare_model.source_semantics` | enum |  | everyone | Regulatory meaning of the saved tariff, independent of source ownership or provenance. Values: `exact_published_tariff`, `official_maximum`, `regulated_range`, `fixed_route_override`, `negotiated_optional`, `source_only`, `unsupported`. |
| `fare.fare_model.calculation_profile` | enum (optional) |  | everyone | Compatibility calculation rules for this saved model. Values: `legacy_scalar_parity_v1`. |
| `fare.fare_model.currency_code` | string |  | everyone | ISO 4217 currency; canonical money amounts use its minor unit. |
| `fare.fare_model.unit_system` | enum |  | everyone | Display distance unit system; explicit meter and second fields retain their stated units. Values: `metric`, `imperial`. |
| `fare.fare_model.timezone` | string |  | everyone | IANA timezone for local tariff schedules. |
| `fare.fare_model.tax_mode` | enum |  | everyone | Whether prices include tax, exclude tax, or have no tax. Values: `included`, `excluded`, `none`. |
| `fare.fare_model.rounding` | object (optional) |  | everyone | Explicit monetary rounding policy. |
| `fare.fare_model.rounding.stage` | enum |  | everyone | Pricing stage at which monetary rounding applies. Values: `none`, `meter`, `line_item`, `tax`, `total`. |
| `fare.fare_model.rounding.increment_minor` | number (optional) |  | everyone | Rounding quantum in integer minor currency units. |
| `fare.fare_model.rounding.mode` | enum |  | everyone | Direction of monetary rounding: nearest, up, or down. Values: `nearest`, `up`, `down`. |
| `fare.fare_model.tariffs` | array |  | everyone | Complete bounded set of pricing tariffs. |
| `fare.fare_model.tariffs[].tariff_id` | string |  | everyone | Semantic tariff identifier used within the model; not a provider or database identifier. |
| `fare.fare_model.tariffs[].display_name` | string (optional) |  | everyone | Human-readable pricing label. |
| `fare.fare_model.tariffs[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare.fare_model.tariffs[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare.fare_model.tariffs[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare.fare_model.tariffs[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare.fare_model.tariffs[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare.fare_model.tariffs[].activation_conditions` | object (optional) |  | everyone | Service and pickup conditions that select this tariff. |
| `fare.fare_model.tariffs[].activation_conditions.service_class` | enum |  | everyone | Service class required for tariff activation. Values: `standard`, `airport`, `wheelchair`, `premium`, `van`, `motorcycle`, `auto_rickshaw`, `jurisdiction_specific`. |
| `fare.fare_model.tariffs[].activation_conditions.pickup_location_tags` | array |  | everyone | Pickup categories applicable to the tariff or rule. |
| `fare.fare_model.tariffs[].meter_logic` | object\|object |  | everyone | Complete typed meter calculation: continuous components or whichever-first pulses. |
| `fare.fare_model.tariffs[].minimum_fare_minor` | number (optional) |  | everyone | Minimum charge in integer minor currency units. |
| `fare.fare_model.booking_rules` | array |  | everyone | Fixed booking-channel charges and their optional schedules. |
| `fare.fare_model.booking_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare.fare_model.booking_rules[].channel` | enum |  | everyone | Booking channel to which the charge applies. Values: `street_hail`, `dispatch`, `phone`, `app`, `web`, `stand`, `airport_queue`. |
| `fare.fare_model.booking_rules[].amount_minor` | number |  | everyone | Charge in integer minor currency units. |
| `fare.fare_model.booking_rules[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare.fare_model.booking_rules[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare.fare_model.booking_rules[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare.fare_model.booking_rules[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare.fare_model.booking_rules[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare.fare_model.additive_rules` | array |  | everyone | Conditional fixed or percentage pricing additions. |
| `fare.fare_model.additive_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare.fare_model.additive_rules[].type` | enum |  | everyone | Category of conditional pricing addition. Values: `booking`, `dispatch`, `passenger`, `luggage`, `vehicle_class`, `airport_pickup`, `port_pickup`, `station_pickup`, `night`, `peak`, `holiday`, `jurisdiction_specific`. |
| `fare.fare_model.additive_rules[].amount` | object\|object |  | everyone | Fixed minor-unit amount or percentage with an explicit calculation base. |
| `fare.fare_model.additive_rules[].schedule` | object (optional) |  | everyone | Local-time conditions for this tariff or rule. |
| `fare.fare_model.additive_rules[].schedule.days` | array |  | everyone | Weekdays on which the local schedule starts. |
| `fare.fare_model.additive_rules[].schedule.start_local_time` | string |  | everyone | Schedule start in local HH:mm time. |
| `fare.fare_model.additive_rules[].schedule.end_local_time` | string |  | everyone | Schedule end in local HH:mm time; earlier end crosses midnight, equal start and end means a full day. |
| `fare.fare_model.additive_rules[].schedule.holiday_behavior` | enum |  | everyone | Whether holidays are included, excluded, or required. Values: `include`, `exclude`, `only`. |
| `fare.fare_model.additive_rules[].service_classes` | array (optional) |  | everyone | Service classes to which this rule applies. |
| `fare.fare_model.additive_rules[].pickup_location_tags` | array (optional) |  | everyone | Pickup categories applicable to the tariff or rule. |
| `fare.fare_model.passthrough_rules` | array |  | everyone | Rules for passing actual, manual, or estimated costs to the rider. |
| `fare.fare_model.passthrough_rules[].rule_id` | string |  | everyone | Semantic rule identifier within this pricing model. |
| `fare.fare_model.passthrough_rules[].type` | enum |  | everyone | Category of passthrough cost. Values: `toll`, `parking`, `ferry`, `airport_fee`, `manual_extra`, `jurisdiction_specific`. |
| `fare.fare_model.passthrough_rules[].mode` | enum |  | everyone | Whether the passthrough cost is actual, manually entered, or estimated. Values: `actual`, `manual`, `estimated`. |
| `fare.fare_model.passthrough_rules[].taxable` | boolean |  | everyone | Whether this passthrough cost is taxable. |
| `fare.fare_model.passthrough_rules[].display_name` | string (optional) |  | everyone | Human-readable pricing label. |
| `fare.fare_model.passthrough_rules[].default_amount_minor` | number (optional) |  | everyone | Default cost in integer minor currency units. |
| `fare.fare_model.passthrough_rules[].application` | enum (optional) |  | everyone | Whether the passthrough charge is required or optional. Values: `required`, `optional`. |
| `fare.fare_model.capabilities` | object (optional) |  | everyone | Saved model support and client/entitlement requirements. |
| `fare.fare_model.capabilities.support_level` | enum |  | everyone | Supported calculation level for the saved pricing model. Values: `legacy_scalar`, `source_only`, `estimate_capable`, `live_meter_capable`, `unsupported`. |
| `fare.fare_model.capabilities.required_client_capabilities` | array |  | everyone | Capabilities a client must support before using this model. |
| `fare.fare_model.capabilities.entitlement_requirements` | object (optional) |  | everyone | Paid access requirements for authoring or personal live use. |
| `fare.fare_model.capabilities.entitlement_requirements.advanced_authoring` | array |  | everyone | Entitlements required to author advanced pricing. |
| `fare.fare_model.capabilities.entitlement_requirements.personal_live_use` | array |  | everyone | Entitlements required for personal live metering. |
| `fare.fare_model.capabilities.unsupported_reason` | string (optional) |  | everyone | Reason this saved model is not supported, when present. |
| `fare.pricing_status` | enum |  | everyone | Unsupported legacy pricing is not silently treated as complete; see limitations. Values: `supported`, `unsupported_legacy`. |
| `fare.limitations` | array |  | everyone | Concrete unsupported saved fields. Do not quote a complete price when nonempty. |
## FareReadPage

A bounded page of authorized fare headlines.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Authorized fare headlines. |
| `items[].display_name` | string\|null |  | everyone | Fare name shown to drivers and riders. |
| `items[].currency_code` | string\|null |  | everyone | Saved currency, or null when legacy data omitted it. Never inferred or backfilled by these reads. |
| `items[].base` | number | major currency units | everyone | Flag-drop / base fare in major currency units (e.g. 3.50 = $3.50). |
| `items[].minimum_fare` | number | major currency units | everyone | Minimum total fare in major currency units. |
| `items[].distance_rate` | number | major currency units per mile or km | everyone | Rate per distance unit (mile, or kilometer when `metric` is true) in major units. |
| `items[].minute_rate` | number | major currency units per minute | everyone | Rate per minute in major currency units. |
| `items[].wait_time_minute_rate` | number | major currency units per minute | everyone | Rate per minute of waiting in major currency units. |
| `items[].metric` | boolean |  | everyone | True when distance_rate is per kilometer; false when per mile. |
| `items[].id` | string |  | everyone | Fare id. |
| `items[].source` | enum |  | everyone | Custom fare or saved published tariff; published tariffs are read-only. Values: `custom`, `saved_official`. |
| `items[].has_advanced_pricing` | boolean |  | everyone | True when headline rates do not describe all pricing; inspect get_fare before quoting or changing rates. |
| `items[].hidden_from_drivers` | boolean |  | everyone | Whether this fleet fare is hidden from drivers. Hidden fares are admin-only. |
| `next_cursor` | string\|null |  | everyone | Next-page cursor, or null. |
| `has_more` | boolean |  | everyone | Whether another page exists. |
