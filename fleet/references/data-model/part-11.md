# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## WebsitePageWrite

WebsitePageWrite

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
| `page` | object\|null |  | everyone | Complete stored page returned by a scoped read or confirmed write, including an explicit committed deletion state. |
| `page.id` | string |  | everyone | Website page ID. |
| `page.fleet_id` | string |  | everyone | Owning fleet ID. |
| `page.name` | string |  | everyone | Complete public title. |
| `page.slug` | string |  | everyone | Exact public URL segment. |
| `page.content` | string\|null |  | everyone | Complete public Markdown content, or null; never silently truncated. |
| `page.external_url` | string\|null |  | everyone | External destination, or null for a Markdown page. |
| `page.created_at` | string\|null |  | everyone | Creation timestamp, or null for legacy data. |
| `page.deleted` | boolean |  | everyone | True only for the committed deletion result; the other fields describe the removed page. |
## QuoteActionResult

Committed quote action and truthful notification processing state without recipient or provider details.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `quote` | object |  | everyone | Frozen committed quote facts. |
| `quote.id` | string |  | everyone | Meter quote identifier. |
| `quote.fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `quote.status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `quote.revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `quote.currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `quote.total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `quote.custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `quote.pickup_at` | string |  | everyone | Scheduled pickup time. |
| `quote.expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `quote.created_at` | string |  | everyone | Creation timestamp. |
| `quote.updated_at` | string |  | everyone | Last stored change timestamp. |
| `quote.sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `quote.is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `quote.is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
| `notification_state` | enum |  | everyone | Processing state only; does not prove provider acceptance or rider delivery. Started or uncertain attempts are not automatically resent. Values: `not_required`, `queued`, `completed`, `manual_handoff`, `superseded`. |
## QuoteActionWrite

Saved quote lifecycle confirmation and immutable committed outcome; no booking or money movement.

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
| `action` | object |  | everyone | Committed quote action and truthful notification processing state without recipient or provider details. |
| `action.quote` | object |  | everyone | Frozen committed quote facts. |
| `action.quote.id` | string |  | everyone | Meter quote identifier. |
| `action.quote.fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `action.quote.status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `action.quote.revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `action.quote.currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `action.quote.total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `action.quote.custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `action.quote.pickup_at` | string |  | everyone | Scheduled pickup time. |
| `action.quote.expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `action.quote.created_at` | string |  | everyone | Creation timestamp. |
| `action.quote.updated_at` | string |  | everyone | Last stored change timestamp. |
| `action.quote.sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `action.quote.is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `action.quote.is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
| `action.notification_state` | enum |  | everyone | Processing state only; does not prove provider acceptance or rider delivery. Started or uncertain attempts are not automatically resent. Values: `not_required`, `queued`, `completed`, `manual_handoff`, `superseded`. |
## QuoteSummary

An authorized stored quote summary, excluding contact details, notes, preview/receipt internals, private delivery links and conversion leases.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Meter quote identifier. |
| `fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `pickup_at` | string |  | everyone | Scheduled pickup time. |
| `expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `created_at` | string |  | everyone | Creation timestamp. |
| `updated_at` | string |  | everyone | Last stored change timestamp. |
| `sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
## QuoteDetail

Authorized quote detail with minimal current notification processing; excludes job IDs, provider IDs, recipient data and private packets.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Meter quote identifier. |
| `fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `pickup_at` | string |  | everyone | Scheduled pickup time. |
| `expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `created_at` | string |  | everyone | Creation timestamp. |
| `updated_at` | string |  | everyone | Last stored change timestamp. |
| `sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
| `notification` | object\|null |  | everyone | Latest retained delivery marker for this exact revision, or null when none exists. |
| `notification.revision` | number |  | everyone | Exact current quote revision. |
| `notification.state` | enum |  | everyone | Current processing state; completed does not prove recipient delivery. Unknown or started attempts are never automatically resent. Values: `queued`, `processing`, `completed`, `manual_handoff`, `superseded`. |
| `notification.console_url` | string\|null |  | everyone | Existing operator quote detail page for manual handoff, or null for rider scope and other states. No automatic provider replay or money action. |
| `rider_followup_notification` | object\|null |  | everyone | Distinct rider-to-operator request processing for this exact revision. Null for rider scope or when absent; queued/completed is not delivery proof. |
| `rider_followup_notification.revision` | number |  | everyone | Exact current quote revision. |
| `rider_followup_notification.state` | enum |  | everyone | Current processing state; completed does not prove recipient delivery. Unknown or started attempts are never automatically resent. Values: `queued`, `processing`, `completed`, `manual_handoff`, `superseded`. |
| `rider_followup_notification.console_url` | string\|null |  | everyone | Existing operator quote detail page for manual handoff, or null for rider scope and other states. No automatic provider replay or money action. |
## QuotePage

A bounded page of currently authorized stored quotes.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | The page of results, newest first unless the tool says otherwise. |
| `items[].id` | string |  | everyone | Meter quote identifier. |
| `items[].fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `items[].status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `items[].revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `items[].currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `items[].total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `items[].custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `items[].pickup_at` | string |  | everyone | Scheduled pickup time. |
| `items[].expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `items[].created_at` | string |  | everyone | Creation timestamp. |
| `items[].updated_at` | string |  | everyone | Last stored change timestamp. |
| `items[].sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `items[].is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `items[].is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
| `next_cursor` | string\|null |  | everyone | Send this back as `cursor` to fetch the next page. Null when there are no more results. |
| `has_more` | boolean |  | everyone | True when another page exists. |
## QuoteWrite

Saved quote creation or pricing preview and immutable committed outcome; does not send or convert the quote.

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
| `quote` | object |  | everyone | An authorized stored quote summary, excluding contact details, notes, preview/receipt internals, private delivery links and conversion leases. |
| `quote.id` | string |  | everyone | Meter quote identifier. |
| `quote.fleet_id` | string\|null |  | everyone | Owning fleet, or null for an individually owned quote. |
| `quote.status` | enum |  | everyone | Stored quote status; converted means a booking was created. Values: `draft`, `open`, `converted`, `declined`, `expired`, `withdrawn`. |
| `quote.revision` | number |  | everyone | Current price revision, used when confirming a proposed change. |
| `quote.currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `quote.total_unit_amount` | number | minor currency units | everyone | Current quoted total in this currency’s minor units, including the stored custom-price decision. |
| `quote.custom_price_unit_amount` | number\|null | minor currency units | everyone | Custom total in currency minor units, or null when using the estimate. |
| `quote.pickup_at` | string |  | everyone | Scheduled pickup time. |
| `quote.expires_at` | string |  | everyone | Stored confirmation deadline; does not by itself reserve availability. |
| `quote.created_at` | string |  | everyone | Creation timestamp. |
| `quote.updated_at` | string |  | everyone | Last stored change timestamp. |
| `quote.sent_at` | string\|null |  | everyone | Most recent send timestamp, or null; not proof of notification delivery. |
| `quote.is_asap` | boolean |  | everyone | Whether the quote requests pickup as soon as possible. |
| `quote.is_time_booking` | boolean |  | everyone | Whether this quote is for a time-based booking. |
## MeterPayStatus

Read-only Meter Pay readiness with safe setup guidance and no provider IDs, URLs or KYC values.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `scope` | enum |  | everyone | Own account or explicitly selected fleet payment recipient. Values: `me`, `fleet`. |
| `fleet_id` | string\|null |  | everyone | Selected Meter fleet ID, or null for your own account. |
| `account_connected` | boolean |  | everyone | Whether an existing payment account is connected. |
| `country` | string\|null |  | everyone | Payment account or detected country code, when known. |
| `status` | enum |  | everyone | Current Meter Pay readiness stage. Values: `not_started`, `unsupported`, `requirements_due`, `pending_verification`, `restricted`, `ready`. |
| `payments_ready` | boolean |  | everyone | Whether this account can accept payments. |
| `payouts_ready` | boolean |  | everyone | Whether this account can receive payouts. |
| `tap_to_pay_ready` | boolean |  | everyone | Account and selected fleet support Tap to Pay. Device, OS and location eligibility must still be checked in the app. |
| `blockers` | array |  | everyone | Plain-language setup or readiness blockers, without provider identifiers. |
| `missing` | array |  | everyone | Required information categories and safe explanations; no raw provider field paths or personal values. |
| `missing[].category` | enum |  | everyone | Safe category of required account information. Values: `address`, `bank_account`, `business_profile`, `company`, `contact`, `director`, `document`, `executive`, `identity`, `individual`, `owner`, `representative`, `tax`, `terms_of_service`, `other`, `risk`. |
| `missing[].description` | string |  | everyone | Safe explanation of the missing information. |
| `missing[].status` | enum |  | everyone | When the information is required or whether verification is pending. Values: `currently_due`, `past_due`, `eventually_due`, `pending_verification`. |
| `management_action` | enum |  | everyone | Send this action to get_action_link; include fleet_id for fleet scope. Values: `meter_pay_setup`, `meter_pay_manage`. |
| `checked_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
## SubscriptionOverview

Read-only plan and subscription state with the hand-off actions to upgrade, change, cancel or update payment. No provider IDs, invoices or card details.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `plan` | enum |  | everyone | Plan the account is entitled to right now. meter_fleet includes Pro features. Values: `free`, `meter_pro`, `meter_fleet`, `meter_pro_and_fleet`. |
| `plan_check` | enum |  | everyone | live: read from the entitlement service. stored: that service was unavailable, so plan is derived from stored subscriptions and may miss granted access. Values: `live`, `stored`. |
| `pro_features_unlocked` | boolean |  | everyone | Whether Pro driver features (unlimited trips and premium tools) are unlocked, by Pro or by Fleet. |
| `subscriptions` | array |  | everyone | The current (or most recent) subscription per product family, newest first. Empty when the account never subscribed. |
| `subscriptions[].family` | enum |  | everyone | Product family of the subscription. other: a legacy add-on such as ad-free. Values: `pro`, `fleet`, `other`. |
| `subscriptions[].product_name` | string\|null |  | everyone | Product name as billed, when known. |
| `subscriptions[].status` | enum |  | everyone | Billing status. past_due: a renewal payment failed and is being retried; access continues while retrying. Values: `active`, `trialing`, `past_due`, `unpaid`, `incomplete`, `incomplete_expired`, `paused`, `canceled`. |
| `subscriptions[].gives_access` | boolean |  | everyone | Whether this subscription unlocks its plan right now (active, trialing or past_due within its period). |
| `subscriptions[].purchase_source` | enum |  | everyone | Who billed it: stripe_web (Meter web checkout), app_store, play_store, promotional (granted by Meter) or other. Values: `stripe_web`, `app_store`, `play_store`, `promotional`, `other`. |
| `subscriptions[].billing_model` | enum |  | everyone | flat: one fixed price per interval. per_active_driver: billed for each active driver in the period. store: priced and billed by the App Store or Google Play. Values: `flat`, `per_active_driver`, `store`. |
| `subscriptions[].price` | object\|null |  | everyone | List price per period for web (Stripe) subscriptions; null for store purchases, whose price is set by the store. |
| `subscriptions[].price.amount_minor` | number | minor currency units | everyone | Amount in the currency's minor unit (cents for USD/EUR, yen for JPY). Divide by 100 for most currencies. |
| `subscriptions[].price.currency` | string |  | everyone | ISO 4217 currency code, lower- or upper-case as stored (e.g. "usd", "EUR"). |
| `subscriptions[].price.interval` | enum |  | everyone | Billing interval. Values: `day`, `week`, `month`, `year`. |
| `subscriptions[].price.interval_count` | number |  | everyone | Number of intervals per billing period. |
| `subscriptions[].seats` | number\|null |  | everyone | Billed quantity reported by the provider (for per-driver fleet billing, drivers in the current period), or null. |
| `subscriptions[].trial_ends_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `subscriptions[].current_period_end` | string\|null | ISO 8601 | everyone | End of the current paid period: the renewal date, or the access end date when cancel_at_period_end is true. |
| `subscriptions[].cancel_at_period_end` | boolean |  | everyone | True when cancellation is scheduled: access continues until current_period_end and the subscription does not renew. |
| `subscriptions[].manage` | object |  | everyone | How the human manages this purchase. |
| `subscriptions[].manage.where` | enum |  | everyone | Where the human changes, cancels or updates payment for this purchase. Store purchases can only be changed in that store; none means nothing to manage (granted access). Values: `meter_console`, `app_store`, `play_store`, `none`. |
| `subscriptions[].manage.actions` | array |  | everyone | get_action_link actions that open the right place, in order of usefulness. Include fleet_id for a fleet subscription when the caller owns it. |
| `granted_access` | array |  | everyone | Plans unlocked without a paid subscription on this account, such as a Meter promotion or membership of a paid fleet. Nothing to cancel or pay. |
| `granted_access[].family` | enum |  | everyone | pro: Meter Pro (driver features). fleet: Meter Fleet (a fleet's team, booking and dispatch features; also unlocks Pro features for the subscriber). Values: `pro`, `fleet`. |
| `granted_access[].expires_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `store_notice` | object\|null |  | everyone | Latest store cancellation or refund that still applies, the same notice the Meter app shows, or null. |
| `store_notice.type` | enum |  | everyone | What the App Store or Google Play reported. Values: `cancellation_scheduled`, `refund_processed`. |
| `store_notice.platform` | enum\|null |  | everyone | Store platform of the purchase, when known. Values: `android`, `ios`. |
| `store_notice.occurred_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `store_notice.effective_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `fleets` | array |  | everyone | Fleets the caller owns or administers, with their subscription state. Drivers' fleets are not listed. |
| `fleets[].fleet_id` | string |  | everyone | Meter fleet ID. |
| `fleets[].fleet_name` | string\|null |  | everyone | Fleet name. |
| `fleets[].role` | enum |  | everyone | Role in the fleet. owner: created the fleet and controls billing; admin: manages members, vehicles, bookings and money; driver: drives and sees only their own trips, bookings and earnings. Values: `owner`, `admin`, `driver`. |
| `fleets[].billing_status` | enum |  | everyone | Status of the fleet owner's Meter Fleet subscription; none when the fleet has never subscribed. Values: `active`, `trialing`, `past_due`, `unpaid`, `incomplete`, `incomplete_expired`, `paused`, `canceled`, `none`. |
| `fleets[].billing_active` | boolean |  | everyone | Whether fleet billing counts as active (active, trialing or past_due). Fleet features lock when false. |
| `fleets[].operational` | boolean |  | everyone | Whether the fleet is onboarded and paid, so fleet tools and driver features work. |
| `fleets[].manage_actions` | array |  | everyone | get_action_link actions for this fleet's billing (include fleet_id). Empty for admins: only the owner manages fleet billing. |
| `upgrade_actions` | array |  | everyone | get_action_link actions that start a plan this account does not have yet. Call list_plans to compare plans first. |
| `checked_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
