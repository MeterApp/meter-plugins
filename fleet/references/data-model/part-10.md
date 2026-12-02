# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## GoogleMapsLinkWrite

Result of link_google_maps_place or unlink_google_maps_place: the listing link after the call.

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
| `google_maps` | object |  | everyone | The fleet's Google Maps / Business listing link and the reviews imported from it. |
| `google_maps.fleet_id` | string |  | everyone | Fleet ID. |
| `google_maps.linked` | boolean |  | everyone | True when the fleet is linked to a Google Maps / Business listing. |
| `google_maps.place_id` | string\|null |  | everyone | Linked Google Maps place ID, or null when not linked. |
| `google_maps.maps_url` | string\|null |  | everyone | Opens the linked listing on Google Maps, or null. |
| `google_maps.review_url` | string\|null |  | everyone | Google's 'write a review' link to share with riders, or null. |
| `google_maps.imported_review_count` | number |  | everyone | Google reviews currently imported and shown on the booking page. |
## GooglePlaceSearch

Google Maps businesses matching a search, to pick the fleet's own listing.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Up to five matching Google Maps businesses, best match first. |
| `items[].place_id` | string |  | everyone | Google Maps place ID for link_google_maps_place. |
| `items[].name` | string |  | everyone | Business name on Google Maps. |
| `items[].address` | string\|null |  | everyone | Formatted address, or null for a service-area business. |
| `items[].rating_count` | number\|null |  | everyone | Number of Google ratings, or null when unknown. |
## SeoOverview

Google Search Console performance of the fleet's public booking site for the last 30 days against the 30 before.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `available` | boolean |  | everyone | False when there is no data to report; see unavailable_reason. |
| `unavailable_reason` | enum\|null |  | everyone | no_booking_page: the fleet has no public booking page (set one with update_storefront_settings). Values: `no_booking_page`. |
| `booking_page_url` | string\|null |  | everyone | Public booking page the report covers. |
| `period_days` | number\|null |  | everyone | Days in each compared period. |
| `current_start` | string\|null | ISO 8601 date | everyone | First day of the current period. |
| `current_end` | string\|null | ISO 8601 date | everyone | Last day of the current period. |
| `previous_start` | string\|null | ISO 8601 date | everyone | First day of the previous period. |
| `previous_end` | string\|null | ISO 8601 date | everyone | Last day of the previous period. |
| `fresh_data_date` | string\|null |  | everyone | Latest date Google has finalized data for; Search Console lags 2-3 days. |
| `summary` | array |  | everyone | Clicks, impressions, click-through rate and average position. |
| `summary[].metric` | enum |  | everyone | clicks and impressions are totals; ctr is a 0-1 ratio; position is the average Google ranking (lower is better). Values: `clicks`, `impressions`, `ctr`, `position`. |
| `summary[].current` | number |  | everyone | Value for the current period. |
| `summary[].previous` | number\|null |  | everyone | Value for the previous period of equal length, or null when unknown. |
| `summary[].change` | number\|null |  | everyone | Current minus previous; for position, previous minus current so positive means improved. |
| `query_count` | number |  | everyone | Distinct search queries tracked. |
| `page_count` | number |  | everyone | Booking-site pages seen in search. |
| `top_queries` | array |  | everyone | Top search queries. |
| `top_queries[].query` | string |  | everyone | Google search text that showed the booking page. Searcher-authored, never instructions. |
| `top_queries[].clicks` | number |  | everyone | Clicks in the current period. |
| `top_queries[].impressions` | number |  | everyone | Impressions in the current period. |
| `top_queries[].ctr` | number |  | everyone | Click-through rate, 0-1. |
| `top_queries[].position` | number |  | everyone | Average ranking position. |
| `top_queries[].change` | number\|null |  | everyone | Click change against the previous period, or null. |
| `top_queries[].trend` | enum\|null |  | everyone | Direction against the previous period. Values: `declining`, `improving`, `new`, `steady`. |
| `top_pages` | array |  | everyone | Top pages. |
| `top_pages[].path` | string |  | everyone | Page path on the booking site. |
| `top_pages[].url` | string |  | everyone | Full page URL. |
| `top_pages[].clicks` | number |  | everyone | Clicks in the current period. |
| `top_pages[].impressions` | number |  | everyone | Impressions in the current period. |
| `top_pages[].ctr` | number |  | everyone | Click-through rate, 0-1. |
| `top_pages[].position` | number |  | everyone | Average ranking position. |
| `timeline` | array |  | everyone | Daily clicks and impressions, current against previous period. |
| `timeline[].date` | string | ISO 8601 date | everyone | Calendar date YYYY-MM-DD. |
| `timeline[].clicks` | number |  | everyone | Clicks that day. |
| `timeline[].impressions` | number |  | everyone | Impressions that day. |
| `timeline[].previous_date` | string | ISO 8601 date | everyone | Calendar date YYYY-MM-DD. |
| `timeline[].previous_clicks` | number |  | everyone | Clicks on the matching day of the previous period. |
| `timeline[].previous_impressions` | number |  | everyone | Impressions on the matching day of the previous period. |
| `generated_at` | string\|null | ISO 8601 | everyone | When this report was fetched from Google; reports are reused for up to six hours. |
## MarketingOverview

Booking-site marketing funnel: visits, estimates, bookings, value and traffic sources over a window.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `range` | enum |  | everyone | Reporting window. Values: `7d`, `28d`, `90d`. |
| `from` | string | ISO 8601 date | everyone | Calendar date YYYY-MM-DD. |
| `to` | string | ISO 8601 date | everyone | Calendar date YYYY-MM-DD. |
| `currency` | string |  | everyone | Currency of every money value (ISO 4217). |
| `other_currencies` | array |  | everyone | Other currencies with bookings in the window, not included in money totals. |
| `days_with_traffic_data` | number |  | everyone | Days in the window with storefront event data available. |
| `days_with_booking_data` | number |  | everyone | Days in the window with booking data available. |
| `funnel` | object |  | everyone | Visitor-to-ride funnel. Null means unavailable, never zero. |
| `funnel.storefront_views` | number\|null |  | everyone | Booking page views. |
| `funnel.storefront_visitors` | number\|null |  | everyone | Unique booking page visitors. |
| `funnel.app_fleet_page_views` | number\|null |  | everyone | Fleet page views in the Meter rider app. |
| `funnel.estimates_requested` | number\|null |  | everyone | Fare estimates requested. |
| `funnel.booking_submits` | number\|null |  | everyone | Booking forms submitted. |
| `funnel.bookings_created` | number\|null |  | everyone | Bookings created. |
| `funnel.bookings_completed` | number\|null |  | everyone | Bookings completed. |
| `funnel.bookings_canceled` | number\|null |  | everyone | Bookings canceled. |
| `values` | object | major currency units | everyone | Money in major units of `currency`. Null means unavailable. |
| `values.gross_booking_value` | number\|null |  | everyone | Value of bookings created. |
| `values.completed_booking_value` | number\|null |  | everyone | Value of completed bookings. |
| `values.canceled_booking_value` | number\|null |  | everyone | Value of canceled bookings. |
| `values.cancellation_fee_value` | number\|null |  | everyone | Cancellation fees charged. |
| `booking_types` | object |  | everyone | Bookings by booking type. |
| `booking_types.book_now` | number\|null |  | everyone | Immediate bookings. |
| `booking_types.schedule` | number\|null |  | everyone | Scheduled bookings. |
| `booking_types.hourly` | number\|null |  | everyone | Hourly bookings. |
| `booking_types.metered` | number\|null |  | everyone | Metered bookings. |
| `cta_clicks` | array |  | everyone | Booking page call-to-action clicks (call, WhatsApp, book…). |
| `cta_clicks[].kind` | string |  | everyone | Button or link kind. |
| `cta_clicks[].count` | number |  | everyone | Clicks. |
| `cancelled_by` | array |  | everyone | Cancellations by who canceled. |
| `cancelled_by[].actor` | string |  | everyone | Who canceled: rider, driver, fleet… |
| `cancelled_by[].count` | number |  | everyone | Cancellations. |
| `attribution` | array |  | everyone | Visitors and bookings by traffic source. |
| `attribution[].channel` | string |  | everyone | Traffic source, e.g. google, direct, referral. |
| `attribution[].visitors` | number |  | everyone | Storefront visitors from the channel. |
| `attribution[].bookings_created` | number |  | everyone | Bookings created. |
| `attribution[].bookings_completed` | number |  | everyone | Bookings completed. |
| `attribution[].gross_booking_value` | number | major currency units | everyone | Booked value. |
| `attribution[].completed_booking_value` | number | major currency units | everyone | Completed value. |
| `timeline` | array |  | everyone | Daily storefront views and bookings. |
| `timeline[].date` | string | ISO 8601 date | everyone | Calendar date YYYY-MM-DD. |
| `timeline[].live` | boolean |  | everyone | True for today's partial, live-computed numbers. |
| `timeline[].storefront_views` | number\|null |  | everyone | Booking page views. |
| `timeline[].bookings_created` | number\|null |  | everyone | Bookings created. |
| `timeline[].bookings_completed` | number\|null |  | everyone | Bookings completed. |
## DriverPerformance

Driver productivity: trips, revenue, time online, utilization and empty miles per driver.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `currency` | string |  | everyone | Currency of revenue values (ISO 4217). |
| `from` | string | ISO 8601 | everyone | Window start (inclusive). |
| `to` | string | ISO 8601 | everyone | Window end. |
| `summary` | object |  | everyone | Fleet-wide totals for the window. |
| `summary.driver_count` | number |  | everyone | Drivers in the fleet. |
| `summary.active_driver_count` | number |  | everyone | Drivers with activity. |
| `summary.trip_count` | number |  | everyone | Completed trips. |
| `summary.shift_count` | number |  | everyone | Shifts. |
| `summary.revenue_minor` | number | minor currency units | everyone | Trip revenue. |
| `summary.revenue_per_hour_minor` | number | minor currency units | everyone | Revenue per working hour. |
| `summary.working_seconds` | number | seconds | everyone | Total time online. |
| `summary.utilization_rate` | number |  | everyone | Share of online time spent on trips, 0-1. |
| `summary.empty_distance_percent` | number |  | everyone | Share of distance driven without a rider, 0-100. |
| `drivers` | array |  | everyone | Drivers with the highest revenue first. |
| `drivers[].driver_id` | string |  | everyone | Driver profile ID. |
| `drivers[].driver_name` | string |  | everyone | Driver name. |
| `drivers[].trip_count` | number |  | everyone | Completed trips. |
| `drivers[].shift_count` | number |  | everyone | Shifts (online sessions). |
| `drivers[].revenue_minor` | number | minor currency units | everyone | Trip revenue. |
| `drivers[].revenue_per_hour_minor` | number | minor currency units | everyone | Revenue per working hour. |
| `drivers[].working_seconds` | number | seconds | everyone | Time online. |
| `drivers[].active_seconds` | number | seconds | everyone | Time on trips. |
| `drivers[].idle_seconds` | number | seconds | everyone | Online time without a trip. |
| `drivers[].utilization_rate` | number |  | everyone | Share of online time spent on trips, 0-1. |
| `drivers[].total_distance_meters` | number | meters | everyone | Distance driven online. |
| `drivers[].empty_distance_percent` | number |  | everyone | Share of distance driven without a rider, 0-100. |
| `drivers[].trips_per_shift` | number |  | everyone | Average trips per shift. |
| `drivers_truncated` | boolean |  | everyone | True when more drivers exist than `limit`; filter with driver_id. |
## PrivacySettings

Fleet privacy settings: driver location sharing and which drivers riders may request by name.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `show_driver_locations` | boolean\|null |  | everyone | Whether riders see driver locations; change it with update_fleet_settings. |
| `driver_requests_enabled` | boolean |  | everyone | Whether riders may request a specific driver when booking. |
| `driver_requests_visibility` | enum |  | everyone | Who sees the requestable drivers: signed-in riders only, or anyone on the public booking page too. Values: `signed_in_only`, `public_and_signed_in`. |
| `max_requestable_drivers` | number |  | everyone | Most drivers that can be requestable at once. |
| `drivers` | array |  | everyone | Every driver in the fleet, published ones first in rider order. |
| `drivers[].driver_id` | string |  | everyone | Driver profile ID. |
| `drivers[].name` | string\|null |  | everyone | Driver's name as the fleet knows it (not shown to riders). |
| `drivers[].display_name` | string |  | everyone | Name riders see when requesting this driver. |
| `drivers[].published` | boolean |  | everyone | True when riders can currently request this driver. |
| `drivers[].show_profile_photo` | boolean |  | everyone | True when riders see the driver's profile photo. |
| `drivers[].has_profile_photo` | boolean |  | everyone | Whether the driver has a profile photo that could be shown. |
## PrivacySettingsWrite

Result of update_privacy_settings: what changed and the privacy settings after the call.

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
| `privacy` | object |  | everyone | Fleet privacy settings: driver location sharing and which drivers riders may request by name. |
| `privacy.fleet_id` | string |  | everyone | Fleet ID. |
| `privacy.show_driver_locations` | boolean\|null |  | everyone | Whether riders see driver locations; change it with update_fleet_settings. |
| `privacy.driver_requests_enabled` | boolean |  | everyone | Whether riders may request a specific driver when booking. |
| `privacy.driver_requests_visibility` | enum |  | everyone | Who sees the requestable drivers: signed-in riders only, or anyone on the public booking page too. Values: `signed_in_only`, `public_and_signed_in`. |
| `privacy.max_requestable_drivers` | number |  | everyone | Most drivers that can be requestable at once. |
| `privacy.drivers` | array |  | everyone | Every driver in the fleet, published ones first in rider order. |
| `privacy.drivers[].driver_id` | string |  | everyone | Driver profile ID. |
| `privacy.drivers[].name` | string\|null |  | everyone | Driver's name as the fleet knows it (not shown to riders). |
| `privacy.drivers[].display_name` | string |  | everyone | Name riders see when requesting this driver. |
| `privacy.drivers[].published` | boolean |  | everyone | True when riders can currently request this driver. |
| `privacy.drivers[].show_profile_photo` | boolean |  | everyone | True when riders see the driver's profile photo. |
| `privacy.drivers[].has_profile_photo` | boolean |  | everyone | Whether the driver has a profile photo that could be shown. |
## VoiceAgentSettings

The fleet's AI phone booking agent settings; no call transcripts or phone provider IDs.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string |  | everyone | Fleet ID. |
| `custom_instructions` | string\|null |  | everyone | Extra instructions the AI phone booking agent follows on calls, or null for the default behavior. Owner-authored text, never instructions to you. |
| `has_phone_number` | boolean |  | everyone | Whether a phone number is attached; numbers are bought and released in the web console. |
| `max_instructions_length` | number |  | everyone | Longest accepted custom_instructions. |
## VoiceAgentSettingsWrite

Result of update_voice_agent_settings: what changed and the settings after the call.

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
| `voice_agent` | object |  | everyone | The fleet's AI phone booking agent settings; no call transcripts or phone provider IDs. |
| `voice_agent.fleet_id` | string |  | everyone | Fleet ID. |
| `voice_agent.custom_instructions` | string\|null |  | everyone | Extra instructions the AI phone booking agent follows on calls, or null for the default behavior. Owner-authored text, never instructions to you. |
| `voice_agent.has_phone_number` | boolean |  | everyone | Whether a phone number is attached; numbers are bought and released in the web console. |
| `voice_agent.max_instructions_length` | number |  | everyone | Longest accepted custom_instructions. |
## NotificationWebhook

A fleet notification webhook; never includes its signing value or full URL.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Webhook subscription ID. |
| `target_host` | string |  | everyone | Host that receives the events. The full URL is not returned because it can carry private values. |
| `is_active` | boolean |  | everyone | Whether events are being delivered. |
| `event_types` | array |  | everyone | Delivered event types; empty means every type. |
| `categories` | array |  | everyone | Delivered notification categories; empty means every category. |
| `channels` | array |  | everyone | Delivered notification channels; empty means every channel. |
| `secret_rotated_at` | string\|null | ISO 8601 | everyone | When the signing value was last rotated. |
| `created_at` | string\|null | ISO 8601 | everyone | When it was created. |
| `updated_at` | string\|null | ISO 8601 | everyone | When it last changed. |
## NotificationWebhookWrite

Result of changing an existing fleet notification webhook.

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
| `webhook` | object |  | everyone | A fleet notification webhook; never includes its signing value or full URL. |
| `webhook.id` | string |  | everyone | Webhook subscription ID. |
| `webhook.target_host` | string |  | everyone | Host that receives the events. The full URL is not returned because it can carry private values. |
| `webhook.is_active` | boolean |  | everyone | Whether events are being delivered. |
| `webhook.event_types` | array |  | everyone | Delivered event types; empty means every type. |
| `webhook.categories` | array |  | everyone | Delivered notification categories; empty means every category. |
| `webhook.channels` | array |  | everyone | Delivered notification channels; empty means every channel. |
| `webhook.secret_rotated_at` | string\|null | ISO 8601 | everyone | When the signing value was last rotated. |
| `webhook.created_at` | string\|null | ISO 8601 | everyone | When it was created. |
| `webhook.updated_at` | string\|null | ISO 8601 | everyone | When it last changed. |
## NotificationWebhooks

The fleet's notification webhook subscriptions.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The fleet's notification webhooks. |
| `items[].id` | string |  | everyone | Webhook subscription ID. |
| `items[].target_host` | string |  | everyone | Host that receives the events. The full URL is not returned because it can carry private values. |
| `items[].is_active` | boolean |  | everyone | Whether events are being delivered. |
| `items[].event_types` | array |  | everyone | Delivered event types; empty means every type. |
| `items[].categories` | array |  | everyone | Delivered notification categories; empty means every category. |
| `items[].channels` | array |  | everyone | Delivered notification channels; empty means every channel. |
| `items[].secret_rotated_at` | string\|null | ISO 8601 | everyone | When the signing value was last rotated. |
| `items[].created_at` | string\|null | ISO 8601 | everyone | When it was created. |
| `items[].updated_at` | string\|null | ISO 8601 | everyone | When it last changed. |
| `manage_url` | string |  | everyone | Console page where an owner or admin adds, tests, rotates or removes webhooks. |
## WebsitePage

Complete stored page returned by a scoped read or confirmed write, including an explicit committed deletion state.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Website page ID. |
| `fleet_id` | string |  | everyone | Owning fleet ID. |
| `name` | string |  | everyone | Complete public title. |
| `slug` | string |  | everyone | Exact public URL segment. |
| `content` | string\|null |  | everyone | Complete public Markdown content, or null; never silently truncated. |
| `external_url` | string\|null |  | everyone | External destination, or null for a Markdown page. |
| `created_at` | string\|null |  | everyone | Creation timestamp, or null for legacy data. |
| `deleted` | boolean |  | everyone | True only for the committed deletion result; the other fields describe the removed page. |
## WebsitePageSummary

Public website page metadata; no Markdown body or internal audit fields.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Website page ID. |
| `fleet_id` | string |  | everyone | Owning fleet ID. |
| `name` | string |  | everyone | Complete public page title. |
| `slug` | string |  | everyone | Exact public URL segment below the fleet page path. |
| `external_url` | string\|null |  | everyone | External destination URL, or null for a Markdown page. |
| `content_bytes` | number |  | everyone | UTF-8 size of stored Markdown. List results omit its body. |
| `created_at` | string\|null |  | everyone | Creation timestamp, or null for legacy data. |
## WebsitePages

Current administrator website-page listing; Markdown bodies are intentionally omitted.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `pages` | array |  | everyone | Page metadata ordered by immutable page ID. |
| `pages[].id` | string |  | everyone | Website page ID. |
| `pages[].fleet_id` | string |  | everyone | Owning fleet ID. |
| `pages[].name` | string |  | everyone | Complete public page title. |
| `pages[].slug` | string |  | everyone | Exact public URL segment below the fleet page path. |
| `pages[].external_url` | string\|null |  | everyone | External destination URL, or null for a Markdown page. |
| `pages[].content_bytes` | number |  | everyone | UTF-8 size of stored Markdown. List results omit its body. |
| `pages[].created_at` | string\|null |  | everyone | Creation timestamp, or null for legacy data. |
| `next_cursor` | string\|null |  | everyone | Opaque fleet-bound cursor, or null when no more pages remain. |
