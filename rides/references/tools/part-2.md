# Meter tools reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../tools.md) for all definitions.

## get_ride_status

**Check a ride** · personas: `rider` · read-only · returns `RideStatus`

Status of one of your own rides: stage, pickup and drop-off, scheduled time, the driver's first name, photo, phone and vehicle once assigned, ETA and driver position while the trip is live, what cancelling now would cost, and the receipt page once completed. Other people's bookings return not-found.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Your booking id from request_ride or list_bookings. |

Example:

```json
{"name":"get_ride_status","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333"}}
```
## change_ride

**Change a ride** · personas: `rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideChangeWrite`

Change the pickup time, pickup, drop-off or stops of one of your own bookings. Call with dry_run: true and show the human the new route, time and price (price_before, price_after, price_change_minor); confirm with proposal_id. When next_step is open_link the change needs a higher card hold, which Meter never takes in chat for this assistant: send the human action_link to change and pay on the booking page, and do not confirm. Pickup and time changes close shortly before pickup (the fleet's policy).

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Your booking id from list_bookings or request_ride. |
| `pickup_time` | string (date-time) | no |  | New pickup time, ISO 8601 with offset. Scheduled rides only. |
| `pickup` | string \| object | no |  | New pickup location. |
| `dropoff` | string \| object | no |  | New drop-off location. |
| `stops` | array of string \| object | no |  | Replacement stops in order; [] removes every stop. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"change_ride","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","pickup_time":"2026-10-20T09:00:00-04:00","dry_run":true}}
```
## update_ride_details

**Edit ride notes or flight** · personas: `rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideDetailsWrite`

Set or clear the driver notes or the flight number of one of your own upcoming bookings. Preview with dry_run: true, then confirm with proposal_id. A flight number that matches no flight on the pickup date is refused. The price never changes.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Your booking id from list_bookings or request_ride. |
| `notes` | string \| null | no |  | Notes the driver sees (gate code, luggage …); null clears. |
| `flight_number` | string \| null | no |  | Flight number for an airport pickup, e.g. DL5463; null clears. It must match a real flight on the pickup date. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"update_ride_details","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","notes":"Gate code 4512","dry_run":true}}
```
## respond_to_quote

**Accept or decline a quote** · personas: `rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `QuoteResponseWrite`

Answer a quote a fleet sent you. Preview with dry_run: true and show the route, time, price, expiry and how payment works; confirm with proposal_id. Accepting books the ride. When payment is meter_page (next_step open_link) the human accepts and pays on Meter's quote page: send action_link and do not confirm. Declining is final and tells the fleet.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string (uuid) | yes |  | Quote id from list_quotes or get_quote. |
| `decision` | "accept" \| "decline" | yes |  | accept books the quoted ride; decline turns it down. |
| `reason` | string | no |  | Why you decline, shared with the fleet. Decline only. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"respond_to_quote","arguments":{"quote_id":"11111111-1111-4111-8111-111111111111","decision":"accept","dry_run":true}}
```
## get_rating_prompt

**Ride waiting for a rating** · personas: `rider` · read-only · returns `RatingPrompt`

Your newest completed ride that still waits for a rating (within a week of the ride), or null, plus the reason codes rate_ride accepts. Use it after a ride ends to offer rating and tipping.

No arguments.

Example:

```json
{"name":"get_rating_prompt","arguments":{}}
```
## rate_ride

**Rate a ride** · personas: `rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideRatingWrite`

Rate one of your own completed rides 1-5 stars with optional reasons and comment, within 30 days of the ride. Rating again replaces your earlier rating. Preview with dry_run: true, then confirm with proposal_id. The result includes tip_link, a Meter page where the human may tip; tipping never happens in chat.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Your booking id from list_bookings or request_ride. |
| `rating` | integer | yes |  | Stars, 1-5. |
| `tags` | array of "friendly_professional" \| "excellent_driving" \| "clean_vehicle" \| "on_time" \| "helpful_luggage" \| "great_communication" \| "smooth_pickup_dropoff" \| "driver_behavior" \| "driving_safety" \| "vehicle_cleanliness" \| "driver_late" \| "pickup_dropoff_issue" \| "incorrect_route" \| "communication_problem" \| "vehicle_condition" \| "booking_dispatch_problem" \| "pricing_issue" \| "app_problem" \| "payment_problem" \| "notification_problem" \| "wrong_fare_shown" \| "trip_status_wrong" \| "other" | no |  | Reasons from get_rating_prompt: compliments with 4-5 stars, issues with 1-3 stars. |
| `comment` | string | no |  | Optional comment for the fleet. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"rate_ride","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","rating":5,"tags":["on_time"],"dry_run":true}}
```
## report_ride_issue

**Report a ride problem** · personas: `rider` · writes (preview with `dry_run: true`, then confirm `proposal_id`) · returns `RideIssueReportWrite`

Report an app, booking, dispatch or payment problem with one of your own bookings to Meter support, including cancelled ones. It never changes a rating and is not shown to the driver. Preview with dry_run: true, then confirm with proposal_id; the result carries a support reference number. Refunds go through get_action_link request_refund.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string (uuid) | yes |  | Your booking id from list_bookings or request_ride. |
| `category` | "app_problem" \| "notification_problem" \| "booking_problem" \| "dispatch_problem" \| "wrong_fare_shown" \| "payment_problem" \| "trip_status_wrong" \| "other" | yes |  | What kind of problem. |
| `description` | string | yes |  | What happened, in the rider's words. |
| `dry_run` | boolean | no | `false` | When true, validate and authorize the request and return the would-be changes without writing anything. Always preview before confirming; calls without a saved preview write nothing. |
| `proposal_id` | string (uuid) | no |  | Saved proposal to confirm. Repeat the original intended arguments unchanged after showing the human all changes. |

Example:

```json
{"name":"report_ride_issue","arguments":{"booking_id":"33333333-3333-4333-8333-333333333333","category":"payment_problem","description":"I was charged twice for this ride.","dry_run":true}}
```
## list_quotes

**List quotes** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `QuotePage`

Read bounded currently authorized stored quote facts. Does not create estimates, contact riders, reserve bookings, or query payment providers.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "me" \| "fleet" \| "rider" | no | `"me"` | Individually owned quotes, selected fleet quotes, or quotes attached to the caller as rider. Fleet drivers see only their authored or preferred-driver quotes. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `status` | array of "draft" \| "open" \| "converted" \| "declined" \| "expired" \| "withdrawn" | no |  | Stored lifecycle statuses to include; omitted includes all statuses. |
| `cursor` | string | no |  | Opaque cursor from the previous page's next_cursor. Omit for the first page. |
| `limit` | integer | no | `50` | Page size, 1-100 (default 50). |

Example:

```json
{"name":"list_quotes","arguments":{"scope":"me","limit":50}}
```
## get_quote

**Get quote** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `QuoteDetail`

Read one currently authorized stored quote summary. Stored prices and lifecycle timestamps are facts; they do not prove delivery or payment acceptance.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "me" \| "fleet" \| "rider" | no | `"me"` | Individually owned quotes, selected fleet quotes, or quotes attached to the caller as rider. Fleet drivers see only their authored or preferred-driver quotes. |
| `fleet_id` | string (uuid) | no |  | Fleet id from whoami or list_fleets. Optional when the caller belongs to exactly one fleet. |
| `quote_id` | string (uuid) | yes |  | Quote identifier from list_quotes. |

Example:

```json
{"name":"get_quote","arguments":{"scope":"me","quote_id":"11111111-1111-4111-8111-111111111111"}}
```
## get_action_link

**Open a human action in Meter** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `ActionLink`

Return a Meter link for the human to finish purchases, subscription management, Meter Pay setup, dispute evidence, refund requests, document uploads (a member's: edit_fleet_member), contact changes, deletion, map drawing or downloads. Present the link unchanged with its instructions. This tool never purchases, pays, refunds, deletes, uploads or creates a provider session. Fleet billing and deletion require the owner; other fleet management actions require an owner or admin.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `action` | "subscribe_pro" \| "subscribe_fleet" \| "manage_subscription" \| "manage_store_subscription" \| "change_plan" \| "cancel_subscription" \| "update_payment_method" \| "meter_pay_setup" \| "meter_pay_manage" \| "respond_to_dispute" \| "request_refund" \| "upload_documents" \| "edit_fleet_member" \| "change_email" \| "change_phone" \| "delete_account" \| "delete_fleet" \| "upload_fleet_icon" \| "draw_service_area" \| "download_pay_stub" \| "download_export" \| "add_payment_method" \| "finish_ride_payment" \| "track_ride" \| "review_quote" \| "tip_ride" | yes |  |  |
| `fleet_id` | string (uuid) | no |  | Fleet for fleet actions or a rider's add_payment_method. Meter Pay and subscriptions default to your own account. |
| `target_id` | string (uuid) | no |  | Dispute case or trip ID (respond_to_dispute, request_refund), your booking ID (track_ride, finish_ride_payment, tip_ride), a quote ID sent to you (review_quote), or a member_id (edit_fleet_member). Never a payment-provider ID. |

Example:

```json
{"name":"get_action_link","arguments":{"action":"meter_pay_setup"}}
```
## get_meter_pay_status

**Get Meter Pay status** · personas: `solo_driver, fleet_driver, fleet_admin, fleet_owner, rider` · read-only · returns `MeterPayStatus`

Read Meter Pay payment and payout readiness, missing information and account/fleet Tap to Pay eligibility. Defaults to your own account; explicit fleet scope requires owner/admin access. Never creates or changes a payment account. Status may be cached for 60 seconds; uncached provider reads are limited to 10/minute. Use get_action_link with management_action (and the returned fleet_id for fleet scope) to continue setup or management in Meter.

| Argument | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `scope` | "me" \| "fleet" | no | `"me"` | Own account by default, even for a fleet admin. Fleet scope requires owner/admin access. |
| `fleet_id` | string (uuid) | no |  | Fleet to inspect with fleet scope. May be omitted only for a sole fleet membership. |

Example:

```json
{"name":"get_meter_pay_status","arguments":{"scope":"me"}}
```
