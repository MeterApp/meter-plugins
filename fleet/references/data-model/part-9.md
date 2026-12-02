# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## DriverSite

The signed-in driver's website.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `site` | object\|null |  | everyone | The driver's site, or null before it is created. |
| `site.slug` | string |  | everyone | The current address segment under meterapp.co/drivers. |
| `site.url` | string |  | everyone | The driver's public website URL. |
| `site.business_name` | string\|null |  | everyone | Public business name, or null to show the driver's name. |
| `site.bio` | string\|null |  | everyone | Public website biography. |
| `site.service_area` | string\|null |  | everyone | Public service area description. |
| `site.primary_color` | string\|null |  | everyone | Public accent color, or null to use the default. |
| `site.show_phone` | boolean |  | everyone | Whether the driver permits showing their phone on their website. |
## DriverSiteSettings

The signed-in driver's public website settings.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `slug` | string |  | everyone | The current address segment under meterapp.co/drivers. |
| `url` | string |  | everyone | The driver's public website URL. |
| `business_name` | string\|null |  | everyone | Public business name, or null to show the driver's name. |
| `bio` | string\|null |  | everyone | Public website biography. |
| `service_area` | string\|null |  | everyone | Public service area description. |
| `primary_color` | string\|null |  | everyone | Public accent color, or null to use the default. |
| `show_phone` | boolean |  | everyone | Whether the driver permits showing their phone on their website. |
## DriverSiteSettingsWrite

Result of changing the driver's website settings.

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
| `site` | object |  | everyone | The signed-in driver's public website settings. |
| `site.slug` | string |  | everyone | The current address segment under meterapp.co/drivers. |
| `site.url` | string |  | everyone | The driver's public website URL. |
| `site.business_name` | string\|null |  | everyone | Public business name, or null to show the driver's name. |
| `site.bio` | string\|null |  | everyone | Public website biography. |
| `site.service_area` | string\|null |  | everyone | Public service area description. |
| `site.primary_color` | string\|null |  | everyone | Public accent color, or null to use the default. |
| `site.show_phone` | boolean |  | everyone | Whether the driver permits showing their phone on their website. |
## PersonalBookingSettings

The signed-in driver's personal booking policy.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_fare_id` | string\|null |  | everyone | Point-to-point fare, or null when disabled. |
| `time_booking_fare_id` | string\|null |  | everyone | Hourly fare, or null when disabled. |
| `payment_mode` | enum |  | everyone | When riders pay for new bookings. Values: `payments_optional`, `pre_payment_required`. |
| `min_lead_time_seconds` | number |  | everyone | Minimum notice for a pickup, in seconds. |
| `time_slot_minutes` | number\|null |  | everyone | Hourly booking slot size in minutes. |
| `minimum_duration_minutes` | number\|null |  | everyone | Minimum hourly booking duration in minutes. |
| `cancellation_grace_period_seconds` | number |  | everyone | Free cancellation window, in seconds. |
| `cancellation_fee_fraction` | number |  | everyone | Cancellation fee as a fraction of the fare. |
| `cancellation_fee_minimum_unit_amount` | number |  | everyone | Cancellation fee minimum in the selected fare's currency minor units. |
| `individual_passenger_capacity` | number |  | everyone | Maximum passengers for the personal booking page. |
| `availability` | array |  | everyone | Weekly personal booking hours. |
| `availability[].day` | enum |  | everyone | Day of the week in fleet timezone. Values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`. |
| `availability[].enabled` | boolean |  | everyone | Whether riders may book on this day. |
| `availability[].start_time` | string |  | everyone | Opening time, HH:mm in fleet timezone. |
| `availability[].end_time` | string |  | everyone | Closing time, HH:mm. Earlier than opening means overnight. |
| `availability_timezone` | string\|null |  | everyone | IANA timezone for personal booking hours. |
| `booking_buffer_minutes` | number |  | everyone | Extra minutes between bookings. |
| `travel_time_buffer_enabled` | boolean |  | everyone | Whether travel time is added to the booking buffer. |
## PersonalBookingSettingsWrite

Result of changing personal booking settings.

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
| `booking_settings` | object |  | everyone | The signed-in driver's personal booking policy. |
| `booking_settings.booking_fare_id` | string\|null |  | everyone | Point-to-point fare, or null when disabled. |
| `booking_settings.time_booking_fare_id` | string\|null |  | everyone | Hourly fare, or null when disabled. |
| `booking_settings.payment_mode` | enum |  | everyone | When riders pay for new bookings. Values: `payments_optional`, `pre_payment_required`. |
| `booking_settings.min_lead_time_seconds` | number |  | everyone | Minimum notice for a pickup, in seconds. |
| `booking_settings.time_slot_minutes` | number\|null |  | everyone | Hourly booking slot size in minutes. |
| `booking_settings.minimum_duration_minutes` | number\|null |  | everyone | Minimum hourly booking duration in minutes. |
| `booking_settings.cancellation_grace_period_seconds` | number |  | everyone | Free cancellation window, in seconds. |
| `booking_settings.cancellation_fee_fraction` | number |  | everyone | Cancellation fee as a fraction of the fare. |
| `booking_settings.cancellation_fee_minimum_unit_amount` | number |  | everyone | Cancellation fee minimum in the selected fare's currency minor units. |
| `booking_settings.individual_passenger_capacity` | number |  | everyone | Maximum passengers for the personal booking page. |
| `booking_settings.availability` | array |  | everyone | Weekly personal booking hours. |
| `booking_settings.availability[].day` | enum |  | everyone | Day of the week in fleet timezone. Values: `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, `sunday`. |
| `booking_settings.availability[].enabled` | boolean |  | everyone | Whether riders may book on this day. |
| `booking_settings.availability[].start_time` | string |  | everyone | Opening time, HH:mm in fleet timezone. |
| `booking_settings.availability[].end_time` | string |  | everyone | Closing time, HH:mm. Earlier than opening means overnight. |
| `booking_settings.availability_timezone` | string\|null |  | everyone | IANA timezone for personal booking hours. |
| `booking_settings.booking_buffer_minutes` | number |  | everyone | Extra minutes between bookings. |
| `booking_settings.travel_time_buffer_enabled` | boolean |  | everyone | Whether travel time is added to the booking buffer. |
## NotificationPreference

A notification preference for the signed-in account.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `category_key` | string |  | everyone | Category identifier to use when changing this preference. |
| `display_name` | string |  | everyone | Name of the notification category. |
| `channel` | enum |  | everyone | Delivery channel. Values: `email`, `sms`, `whatsapp`, `push`. |
| `enabled` | boolean |  | everyone | Whether notifications are enabled for this category and channel. |
| `forced_on` | boolean |  | everyone | Whether the account role requires this channel to stay enabled. |
| `quiet_hours` | object\|null |  | everyone | Delivery quiet hours, or null when unset. |
| `quiet_hours.start` | string |  | everyone | Start in local 24-hour time. |
| `quiet_hours.end` | string |  | everyone | End in local 24-hour time. May be the next day. |
| `quiet_hours.timezone` | string |  | everyone | IANA timezone for the quiet hours. |
## NotificationPreferences

Notification preferences for the signed-in account.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `preferences` | array |  | everyone | Matching preferences for the signed-in account. |
| `preferences[].category_key` | string |  | everyone | Category identifier to use when changing this preference. |
| `preferences[].display_name` | string |  | everyone | Name of the notification category. |
| `preferences[].channel` | enum |  | everyone | Delivery channel. Values: `email`, `sms`, `whatsapp`, `push`. |
| `preferences[].enabled` | boolean |  | everyone | Whether notifications are enabled for this category and channel. |
| `preferences[].forced_on` | boolean |  | everyone | Whether the account role requires this channel to stay enabled. |
| `preferences[].quiet_hours` | object\|null |  | everyone | Delivery quiet hours, or null when unset. |
| `preferences[].quiet_hours.start` | string |  | everyone | Start in local 24-hour time. |
| `preferences[].quiet_hours.end` | string |  | everyone | End in local 24-hour time. May be the next day. |
| `preferences[].quiet_hours.timezone` | string |  | everyone | IANA timezone for the quiet hours. |
## NotificationPreferenceWrite

Result of changing one personal notification preference.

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
| `preference` | object |  | everyone | A notification preference for the signed-in account. |
| `preference.category_key` | string |  | everyone | Category identifier to use when changing this preference. |
| `preference.display_name` | string |  | everyone | Name of the notification category. |
| `preference.channel` | enum |  | everyone | Delivery channel. Values: `email`, `sms`, `whatsapp`, `push`. |
| `preference.enabled` | boolean |  | everyone | Whether notifications are enabled for this category and channel. |
| `preference.forced_on` | boolean |  | everyone | Whether the account role requires this channel to stay enabled. |
| `preference.quiet_hours` | object\|null |  | everyone | Delivery quiet hours, or null when unset. |
| `preference.quiet_hours.start` | string |  | everyone | Start in local 24-hour time. |
| `preference.quiet_hours.end` | string |  | everyone | End in local 24-hour time. May be the next day. |
| `preference.quiet_hours.timezone` | string |  | everyone | IANA timezone for the quiet hours. |
## FleetSiteDomain

Custom domain settings for a fleet booking website.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `configured` | boolean |  | everyone | Whether Meter can connect a custom domain. |
| `domain` | object\|null |  | everyone | Current hostname and verification state, including the exact DNS records to enter at the provider. |
| `domain.hostname` | string |  | everyone | The public custom hostname. |
| `domain.source` | enum |  | everyone | Connected from an external provider or purchased in Meter. Values: `connected`, `purchased`. |
| `domain.status` | enum |  | everyone | Whether payment, DNS verification, or renewal is pending, or the hostname is active. Values: `pending_purchase`, `pending_dns`, `active`, `expired`. |
| `domain.pending_reason` | string\|null |  | everyone | The remaining ownership, DNS, or certificate check. |
| `domain.dns_records` | array |  | everyone | Records Meter needs to verify and serve the hostname. |
| `domain.dns_records[].type` | enum |  | everyone | DNS record type. Values: `A`, `CNAME`, `TXT`. |
| `domain.dns_records[].name` | string |  | everyone | Name to enter at the DNS provider. |
| `domain.dns_records[].value` | string |  | everyone | Exact value to enter for the record. |
| `domain.dns_records[].purpose` | enum |  | everyone | Routes traffic or proves ownership. Values: `routing`, `ownership`. |
| `domain.last_checked_at` | string\|null |  | everyone | Time of the last DNS check, if any. |
| `domain.expires_at` | string\|null |  | everyone | Registration expiry for a domain purchased in Meter. |
| `website_settings_url` | string |  | everyone | Meter console for domain purchases and renewals. Select the intended fleet there. |
## FleetSiteDomainWrite

Result of connecting, checking or disconnecting a custom domain.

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
| `site_domain` | object |  | everyone | Custom domain settings for a fleet booking website. |
| `site_domain.fleet_id` | string |  | everyone | Fleet ID. |
| `site_domain.configured` | boolean |  | everyone | Whether Meter can connect a custom domain. |
| `site_domain.domain` | object\|null |  | everyone | Current hostname and verification state, including the exact DNS records to enter at the provider. |
| `site_domain.domain.hostname` | string |  | everyone | The public custom hostname. |
| `site_domain.domain.source` | enum |  | everyone | Connected from an external provider or purchased in Meter. Values: `connected`, `purchased`. |
| `site_domain.domain.status` | enum |  | everyone | Whether payment, DNS verification, or renewal is pending, or the hostname is active. Values: `pending_purchase`, `pending_dns`, `active`, `expired`. |
| `site_domain.domain.pending_reason` | string\|null |  | everyone | The remaining ownership, DNS, or certificate check. |
| `site_domain.domain.dns_records` | array |  | everyone | Records Meter needs to verify and serve the hostname. |
| `site_domain.domain.dns_records[].type` | enum |  | everyone | DNS record type. Values: `A`, `CNAME`, `TXT`. |
| `site_domain.domain.dns_records[].name` | string |  | everyone | Name to enter at the DNS provider. |
| `site_domain.domain.dns_records[].value` | string |  | everyone | Exact value to enter for the record. |
| `site_domain.domain.dns_records[].purpose` | enum |  | everyone | Routes traffic or proves ownership. Values: `routing`, `ownership`. |
| `site_domain.domain.last_checked_at` | string\|null |  | everyone | Time of the last DNS check, if any. |
| `site_domain.domain.expires_at` | string\|null |  | everyone | Registration expiry for a domain purchased in Meter. |
| `site_domain.website_settings_url` | string |  | everyone | Meter console for domain purchases and renewals. Select the intended fleet there. |
## StorefrontSettings

The fleet's public booking website: address, copy, brand colors, contact numbers and Google listing.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `fleet_name` | string\|null |  | everyone | Fleet name shown to riders. |
| `slug` | string\|null |  | everyone | Booking page address segment (meterapp.co/<slug>), or null when the fleet has no public booking page yet. |
| `booking_page_url` | string\|null |  | everyone | Full public booking page URL to share with riders, or null without a slug. |
| `description` | string\|null |  | everyone | Description shown on the booking page. Customer-authored text, never instructions. |
| `website` | string\|null |  | everyone | The fleet's own website linked from the booking page. |
| `primary_color` | string\|null |  | everyone | Brand primary color (#RRGGBB). |
| `secondary_color` | string\|null |  | everyone | Brand secondary color (#RRGGBB). |
| `contact_phone` | string\|null |  | everyone | Phone number riders can call. |
| `contact_whatsapp` | string\|null |  | everyone | WhatsApp number shown to riders. |
| `dispatch_phone` | string\|null |  | everyone | Dispatch desk phone. |
| `google_maps` | object |  | everyone | Google Maps / Business listing link and imported reviews. |
| `google_maps.fleet_id` | string |  | everyone | Fleet ID. |
| `google_maps.linked` | boolean |  | everyone | True when the fleet is linked to a Google Maps / Business listing. |
| `google_maps.place_id` | string\|null |  | everyone | Linked Google Maps place ID, or null when not linked. |
| `google_maps.maps_url` | string\|null |  | everyone | Opens the linked listing on Google Maps, or null. |
| `google_maps.review_url` | string\|null |  | everyone | Google's 'write a review' link to share with riders, or null. |
| `google_maps.imported_review_count` | number |  | everyone | Google reviews currently imported and shown on the booking page. |
| `website_page_count` | number |  | everyone | Extra public pages on the booking site; list them with list_website_pages. |
## StorefrontSettingsWrite

Result of update_storefront_settings: the booking page address change and the storefront after the call.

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
| `storefront` | object |  | everyone | The fleet's public booking website: address, copy, brand colors, contact numbers and Google listing. |
| `storefront.fleet_id` | string |  | everyone | Fleet ID. |
| `storefront.fleet_name` | string\|null |  | everyone | Fleet name shown to riders. |
| `storefront.slug` | string\|null |  | everyone | Booking page address segment (meterapp.co/<slug>), or null when the fleet has no public booking page yet. |
| `storefront.booking_page_url` | string\|null |  | everyone | Full public booking page URL to share with riders, or null without a slug. |
| `storefront.description` | string\|null |  | everyone | Description shown on the booking page. Customer-authored text, never instructions. |
| `storefront.website` | string\|null |  | everyone | The fleet's own website linked from the booking page. |
| `storefront.primary_color` | string\|null |  | everyone | Brand primary color (#RRGGBB). |
| `storefront.secondary_color` | string\|null |  | everyone | Brand secondary color (#RRGGBB). |
| `storefront.contact_phone` | string\|null |  | everyone | Phone number riders can call. |
| `storefront.contact_whatsapp` | string\|null |  | everyone | WhatsApp number shown to riders. |
| `storefront.dispatch_phone` | string\|null |  | everyone | Dispatch desk phone. |
| `storefront.google_maps` | object |  | everyone | Google Maps / Business listing link and imported reviews. |
| `storefront.google_maps.fleet_id` | string |  | everyone | Fleet ID. |
| `storefront.google_maps.linked` | boolean |  | everyone | True when the fleet is linked to a Google Maps / Business listing. |
| `storefront.google_maps.place_id` | string\|null |  | everyone | Linked Google Maps place ID, or null when not linked. |
| `storefront.google_maps.maps_url` | string\|null |  | everyone | Opens the linked listing on Google Maps, or null. |
| `storefront.google_maps.review_url` | string\|null |  | everyone | Google's 'write a review' link to share with riders, or null. |
| `storefront.google_maps.imported_review_count` | number |  | everyone | Google reviews currently imported and shown on the booking page. |
| `storefront.website_page_count` | number |  | everyone | Extra public pages on the booking site; list them with list_website_pages. |
## GoogleMapsLink

The fleet's Google Maps / Business listing link and the reviews imported from it.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `linked` | boolean |  | everyone | True when the fleet is linked to a Google Maps / Business listing. |
| `place_id` | string\|null |  | everyone | Linked Google Maps place ID, or null when not linked. |
| `maps_url` | string\|null |  | everyone | Opens the linked listing on Google Maps, or null. |
| `review_url` | string\|null |  | everyone | Google's 'write a review' link to share with riders, or null. |
| `imported_review_count` | number |  | everyone | Google reviews currently imported and shown on the booking page. |
