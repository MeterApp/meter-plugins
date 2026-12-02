# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## CustomerWrite

Preview or result of create_customer / update_customer: the customer as the Customers page lists them (null in a preview of a customer Meter does not know yet).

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
| `customer` | object\|null |  | everyone | A rider who has booked with the fleet (or with a solo driver). Contact fields follow the web console's customer list. |
| `customer.rider_id` | string |  | everyone | Rider id for get_customer, update_booking or quotes. |
| `customer.first_name` | string\|null |  | everyone | Rider first name, or null. |
| `customer.last_name` | string\|null |  | everyone | Rider last name, or null. |
| `customer.phone` | string\|null |  | owner, admin, self | Rider phone (E.164), or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `customer.email` | string\|null |  | owner, admin, self | Rider email, or null. Only fleet owners/admins and the solo driver who serves the rider see it. |
| `customer.first_seen_at` | string | ISO 8601 | everyone | When the rider first booked with this fleet or driver. |
| `customer.last_booking_at` | string\|null | ISO 8601 | everyone | When the rider last booked, or null. |
## CustomerImport

A customer import: what each row would do (preview) or did (applied).

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string\|null |  | everyone | Fleet the customers belong to, or null for a solo driver's own customers. |
| `totals` | object |  | everyone | Row counts by status. |
| `totals.rows` | number |  | everyone | Rows received. |
| `totals.create` | number |  | everyone | New riders. |
| `totals.add_existing` | number |  | everyone | Existing Meter riders added as customers. |
| `totals.update_name` | number |  | everyone | Existing customers whose missing name is filled. |
| `totals.unchanged` | number |  | everyone | Already customers with nothing to change. |
| `totals.duplicate` | number |  | everyone | Rows repeating an earlier phone or email. |
| `totals.invalid` | number |  | everyone | Rows skipped. |
| `totals.failed` | number |  | everyone | Rows that could not be written (0 in a preview). |
| `rows` | array |  | everyone | Every row with its status, in request order. |
| `rows[].row` | number |  | everyone | 1-based position of the row in the request (CSV rows count from the first line after the header). |
| `rows[].status` | enum |  | everyone | create: a new Meter rider is created and added; add_existing: a rider Meter already knows is added to your customers; update_name: an existing customer gets the missing first/last name; unchanged: already a customer, nothing to do; duplicate: same phone or email as an earlier row, skipped; invalid: skipped, see reason; failed: the row could not be written, see reason. Values: `create`, `add_existing`, `update_name`, `unchanged`, `duplicate`, `invalid`, `failed`. |
| `rows[].reason` | string\|null |  | everyone | Why the row is invalid, a duplicate or failed; null otherwise. |
| `rows[].rider_id` | string\|null |  | everyone | Customer id once known (existing riders in a preview, every written row after confirming); null otherwise. |
| `rows[].first_name` | string\|null |  | everyone | First name from the row, or null. |
| `rows[].last_name` | string\|null |  | everyone | Last name from the row, or null. |
| `rows[].phone` | string\|null |  | owner, admin, self | Phone normalized to E.164, or null. |
| `rows[].email` | string\|null |  | owner, admin, self | Email from the row (lower-case), or null. Used only to find a rider Meter already knows. |
## CustomerImportWrite

Preview or result of import_customers.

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
| `import` | object |  | everyone | A customer import: what each row would do (preview) or did (applied). |
| `import.fleet_id` | string\|null |  | everyone | Fleet the customers belong to, or null for a solo driver's own customers. |
| `import.totals` | object |  | everyone | Row counts by status. |
| `import.totals.rows` | number |  | everyone | Rows received. |
| `import.totals.create` | number |  | everyone | New riders. |
| `import.totals.add_existing` | number |  | everyone | Existing Meter riders added as customers. |
| `import.totals.update_name` | number |  | everyone | Existing customers whose missing name is filled. |
| `import.totals.unchanged` | number |  | everyone | Already customers with nothing to change. |
| `import.totals.duplicate` | number |  | everyone | Rows repeating an earlier phone or email. |
| `import.totals.invalid` | number |  | everyone | Rows skipped. |
| `import.totals.failed` | number |  | everyone | Rows that could not be written (0 in a preview). |
| `import.rows` | array |  | everyone | Every row with its status, in request order. |
| `import.rows[].row` | number |  | everyone | 1-based position of the row in the request (CSV rows count from the first line after the header). |
| `import.rows[].status` | enum |  | everyone | create: a new Meter rider is created and added; add_existing: a rider Meter already knows is added to your customers; update_name: an existing customer gets the missing first/last name; unchanged: already a customer, nothing to do; duplicate: same phone or email as an earlier row, skipped; invalid: skipped, see reason; failed: the row could not be written, see reason. Values: `create`, `add_existing`, `update_name`, `unchanged`, `duplicate`, `invalid`, `failed`. |
| `import.rows[].reason` | string\|null |  | everyone | Why the row is invalid, a duplicate or failed; null otherwise. |
| `import.rows[].rider_id` | string\|null |  | everyone | Customer id once known (existing riders in a preview, every written row after confirming); null otherwise. |
| `import.rows[].first_name` | string\|null |  | everyone | First name from the row, or null. |
| `import.rows[].last_name` | string\|null |  | everyone | Last name from the row, or null. |
| `import.rows[].phone` | string\|null |  | owner, admin, self | Phone normalized to E.164, or null. |
| `import.rows[].email` | string\|null |  | owner, admin, self | Email from the row (lower-case), or null. Used only to find a rider Meter already knows. |
## OperatorBooking

A booking an operator creates for a customer: preview, or the created booking.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `booking_id` | string\|null |  | everyone | Created booking id for get_booking; null in a preview. |
| `status` | enum\|null |  | everyone | Booking status after creation; null in a preview. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `fleet_id` | string |  | everyone | Fleet taking the booking. |
| `fleet_name` | string\|null |  | everyone | Fleet display name. |
| `customer` | object |  | everyone | Who rides. |
| `customer.rider_id` | string\|null |  | everyone | Customer id; null in a preview of a customer Meter does not know yet. |
| `customer.first_name` | string\|null |  | everyone | First name, or null. |
| `customer.last_name` | string\|null |  | everyone | Last name, or null. |
| `customer.phone` | string\|null |  | owner, admin, self | Phone (E.164), or null. |
| `customer.email` | string\|null |  | owner, admin, self | Email, or null. |
| `customer.is_new` | boolean |  | everyone | True when confirming creates this customer (a new Meter rider or a rider new to your customers). |
| `pickup` | object |  | everyone | Pickup. |
| `pickup.name` | string\|null |  | everyone | Place name, or null. |
| `pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `dropoff` | object\|null |  | everyone | Drop-off, or null for a metered ride without one. |
| `dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `stops` | array |  | everyone | Intermediate stops in order. |
| `stops[].name` | string\|null |  | everyone | Place name, or null. |
| `stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `pickup_time` | string\|null | ISO 8601 | everyone | Pickup time (ISO 8601 with offset), or null for as soon as possible. |
| `timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `passengers` | number |  | everyone | Passenger count. |
| `ride_option` | object |  | everyone | Ride option booked. |
| `ride_option.ride_option_id` | string |  | everyone | Ride option id. |
| `ride_option.name` | string |  | everyone | Ride option name. |
| `ride_option.capacity` | number\|null |  | everyone | Maximum passengers, or null. |
| `price` | object |  | everyone | Quoted fare the customer pays. |
| `price.amount_minor` | number | minor currency units | everyone | Price the rider is quoted, in minor units. |
| `price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `price.display` | string |  | everyone | Price formatted for the human in the request locale. |
| `price.mode` | enum |  | everyone | fixed: the quoted price is the fare; estimate: the final fare can change (for example overtime); metered: charged by the meter, the amount is an estimate. Values: `fixed`, `estimate`, `metered`. |
| `price.disclosure` | string\|null |  | everyone | Pricing disclosure to show the human before confirming, or null. |
| `payment` | enum |  | everyone | after_trip: nothing is charged at booking; the customer pays the driver after the ride (cash, card in person or an invoice). For upfront payment through a Meter link use create_quote then send_quote instead. Values: `after_trip`. |
| `cancellation_policy` | object |  | everyone | Cancellation policy that applies to the customer. |
| `cancellation_policy.grace_period_seconds` | number | seconds | everyone | Free cancellation window after booking. |
| `cancellation_policy.fee_minor` | number\|null | minor currency units | everyone | Fee for cancelling after the free window, in minor units; null when unknown or none. |
| `cancellation_policy.currency` | string\|null |  | everyone | Currency of the fee, or null. |
| `cancellation_policy.summary` | string |  | everyone | One-sentence policy summary for the human. |
| `notes` | string\|null |  | everyone | Notes for the driver, or null. |
| `flight_number` | string\|null |  | everyone | Flight number, or null. |
| `driver_id` | string\|null |  | everyone | Driver requested for the booking, or null for the fleet's dispatch to pick one. |
| `driver_assignment` | enum |  | everyone | none: no driver chosen. requested: a preview that assigns driver_id on confirm. assigned: the driver has the booking. failed: the booking exists but the assignment was refused; use assign_booking. Values: `none`, `requested`, `assigned`, `failed`. |
| `customer_notifications` | array |  | everyone | How the customer is told about the booking (confirmation with a tracking link). Empty when Meter has no phone or email for them. |
## OperatorBookingWrite

Preview or result of create_booking.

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
| `booking` | object |  | everyone | A booking an operator creates for a customer: preview, or the created booking. |
| `booking.booking_id` | string\|null |  | everyone | Created booking id for get_booking; null in a preview. |
| `booking.status` | enum\|null |  | everyone | Booking status after creation; null in a preview. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `booking.fleet_id` | string |  | everyone | Fleet taking the booking. |
| `booking.fleet_name` | string\|null |  | everyone | Fleet display name. |
| `booking.customer` | object |  | everyone | Who rides. |
| `booking.customer.rider_id` | string\|null |  | everyone | Customer id; null in a preview of a customer Meter does not know yet. |
| `booking.customer.first_name` | string\|null |  | everyone | First name, or null. |
| `booking.customer.last_name` | string\|null |  | everyone | Last name, or null. |
| `booking.customer.phone` | string\|null |  | owner, admin, self | Phone (E.164), or null. |
| `booking.customer.email` | string\|null |  | owner, admin, self | Email, or null. |
| `booking.customer.is_new` | boolean |  | everyone | True when confirming creates this customer (a new Meter rider or a rider new to your customers). |
| `booking.pickup` | object |  | everyone | Pickup. |
| `booking.pickup.name` | string\|null |  | everyone | Place name, or null. |
| `booking.pickup.address` | string\|null |  | everyone | Formatted address, or null. |
| `booking.dropoff` | object\|null |  | everyone | Drop-off, or null for a metered ride without one. |
| `booking.dropoff.name` | string\|null |  | everyone | Place name, or null. |
| `booking.dropoff.address` | string\|null |  | everyone | Formatted address, or null. |
| `booking.stops` | array |  | everyone | Intermediate stops in order. |
| `booking.stops[].name` | string\|null |  | everyone | Place name, or null. |
| `booking.stops[].address` | string\|null |  | everyone | Formatted address, or null. |
| `booking.pickup_time` | string\|null | ISO 8601 | everyone | Pickup time (ISO 8601 with offset), or null for as soon as possible. |
| `booking.timezone` | string\|null |  | everyone | IANA timezone of the pickup. |
| `booking.passengers` | number |  | everyone | Passenger count. |
| `booking.ride_option` | object |  | everyone | Ride option booked. |
| `booking.ride_option.ride_option_id` | string |  | everyone | Ride option id. |
| `booking.ride_option.name` | string |  | everyone | Ride option name. |
| `booking.ride_option.capacity` | number\|null |  | everyone | Maximum passengers, or null. |
| `booking.price` | object |  | everyone | Quoted fare the customer pays. |
| `booking.price.amount_minor` | number | minor currency units | everyone | Price the rider is quoted, in minor units. |
| `booking.price.currency` | string |  | everyone | ISO 4217 currency code, upper-case. |
| `booking.price.display` | string |  | everyone | Price formatted for the human in the request locale. |
| `booking.price.mode` | enum |  | everyone | fixed: the quoted price is the fare; estimate: the final fare can change (for example overtime); metered: charged by the meter, the amount is an estimate. Values: `fixed`, `estimate`, `metered`. |
| `booking.price.disclosure` | string\|null |  | everyone | Pricing disclosure to show the human before confirming, or null. |
| `booking.payment` | enum |  | everyone | after_trip: nothing is charged at booking; the customer pays the driver after the ride (cash, card in person or an invoice). For upfront payment through a Meter link use create_quote then send_quote instead. Values: `after_trip`. |
| `booking.cancellation_policy` | object |  | everyone | Cancellation policy that applies to the customer. |
| `booking.cancellation_policy.grace_period_seconds` | number | seconds | everyone | Free cancellation window after booking. |
| `booking.cancellation_policy.fee_minor` | number\|null | minor currency units | everyone | Fee for cancelling after the free window, in minor units; null when unknown or none. |
| `booking.cancellation_policy.currency` | string\|null |  | everyone | Currency of the fee, or null. |
| `booking.cancellation_policy.summary` | string |  | everyone | One-sentence policy summary for the human. |
| `booking.notes` | string\|null |  | everyone | Notes for the driver, or null. |
| `booking.flight_number` | string\|null |  | everyone | Flight number, or null. |
| `booking.driver_id` | string\|null |  | everyone | Driver requested for the booking, or null for the fleet's dispatch to pick one. |
| `booking.driver_assignment` | enum |  | everyone | none: no driver chosen. requested: a preview that assigns driver_id on confirm. assigned: the driver has the booking. failed: the booking exists but the assignment was refused; use assign_booking. Values: `none`, `requested`, `assigned`, `failed`. |
| `booking.customer_notifications` | array |  | everyone | How the customer is told about the booking (confirmation with a tracking link). Empty when Meter has no phone or email for them. |
## QuoteBookingConversion

A quote turned into a booking by its operator.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `quote_id` | string |  | everyone | Quote converted. |
| `quote_status` | string |  | everyone | Quote status: open/draft in a preview, converted after confirming. |
| `booking_id` | string\|null |  | everyone | Booking created from the quote for get_booking; null in a preview. |
| `booking_status` | enum\|null |  | everyone | Booking status after creation; null in a preview. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `pickup_at` | string\|null | ISO 8601 | everyone | Quoted pickup time (ISO 8601). |
| `currency` | string |  | everyone | ISO 4217 currency code. |
| `total_unit_amount` | number\|null | minor currency units | everyone | Fare the customer pays (custom price when set), in minor units. |
| `payment` | enum |  | everyone | after_trip: the customer pays the driver after the ride; nothing is charged now. Values: `after_trip`. |
| `driver_id` | string\|null |  | everyone | Driver to assign (fleet quotes), or null. |
| `driver_assignment` | enum |  | everyone | none, requested (preview), assigned, or failed (booking exists; use assign_booking). Values: `none`, `requested`, `assigned`, `failed`. |
## QuoteBookingConversionWrite

Preview or result of book_quote.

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
| `conversion` | object |  | everyone | A quote turned into a booking by its operator. |
| `conversion.quote_id` | string |  | everyone | Quote converted. |
| `conversion.quote_status` | string |  | everyone | Quote status: open/draft in a preview, converted after confirming. |
| `conversion.booking_id` | string\|null |  | everyone | Booking created from the quote for get_booking; null in a preview. |
| `conversion.booking_status` | enum\|null |  | everyone | Booking status after creation; null in a preview. Values: `pending`, `confirmed`, `in_progress`, `completed`, `canceled`, `pending_payment`. |
| `conversion.pickup_at` | string\|null | ISO 8601 | everyone | Quoted pickup time (ISO 8601). |
| `conversion.currency` | string |  | everyone | ISO 4217 currency code. |
| `conversion.total_unit_amount` | number\|null | minor currency units | everyone | Fare the customer pays (custom price when set), in minor units. |
| `conversion.payment` | enum |  | everyone | after_trip: the customer pays the driver after the ride; nothing is charged now. Values: `after_trip`. |
| `conversion.driver_id` | string\|null |  | everyone | Driver to assign (fleet quotes), or null. |
| `conversion.driver_assignment` | enum |  | everyone | none, requested (preview), assigned, or failed (booking exists; use assign_booking). Values: `none`, `requested`, `assigned`, `failed`. |
## TripVoidRequest

A request to void a fleet trip and its review. Approving refunds a paid card trip.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `void_request_id` | string |  | everyone | Void request id. |
| `trip_id` | string |  | everyone | Trip the request is for, for get_trip. |
| `status` | enum |  | everyone | pending: waiting for a fleet owner/admin; approved: the trip is voided (a paid card trip was refunded); rejected: the trip stands. Values: `pending`, `approved`, `rejected`. |
| `reason` | string |  | everyone | Why the void was requested. |
| `requested_by` | string |  | everyone | Member who asked for the void. |
| `requested_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `reviewed_by` | string\|null |  | everyone | Owner/admin who approved or rejected it, or null. |
| `reviewed_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `review_note` | string\|null |  | everyone | Reviewer's note, or null. |
## TripVoidRequestWrite

Preview or confirmed trip void request or review.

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
| `void_request` | object |  | everyone | A request to void a fleet trip and its review. Approving refunds a paid card trip. |
| `void_request.void_request_id` | string |  | everyone | Void request id. |
| `void_request.trip_id` | string |  | everyone | Trip the request is for, for get_trip. |
| `void_request.status` | enum |  | everyone | pending: waiting for a fleet owner/admin; approved: the trip is voided (a paid card trip was refunded); rejected: the trip stands. Values: `pending`, `approved`, `rejected`. |
| `void_request.reason` | string |  | everyone | Why the void was requested. |
| `void_request.requested_by` | string |  | everyone | Member who asked for the void. |
| `void_request.requested_at` | string | ISO 8601 | everyone | ISO 8601 timestamp with offset (UTC unless noted). |
| `void_request.reviewed_by` | string\|null |  | everyone | Owner/admin who approved or rejected it, or null. |
| `void_request.reviewed_at` | string\|null | ISO 8601 | everyone | ISO 8601 timestamp with offset, or null when not (yet) known. |
| `void_request.review_note` | string\|null |  | everyone | Reviewer's note, or null. |
## TripNote

A trip's private internal note.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `trip_id` | string |  | everyone | Trip id, for get_trip. |
| `internal_note` | string\|null |  | owner, admin, self | Private note seen only by the trip's driver and fleet owners/admins; null when cleared. |
