# Meter data model (public DTOs)

Generated from the `@meterapp/meter-sdk` DTO schemas; do not edit by hand. Every Meter Rides tool result is validated against one of these objects before it leaves the server, so a field its schema does not list is never returned. Money is in minor currency units (`*_minor`), distances in meters, durations in seconds, timestamps ISO 8601. Some fields are visible only to certain viewers; everyone else gets null or no field.

For an object's fields, call `explain_data` with the tool that returns it (and optionally a field), or read the Data model section of https://www.meterapp.co/llms-full.txt.

- `BookingQuoteEstimate`: Read-only booking price estimates with currency minor units and explicit limitations.
- `FeedbackSubmissionWrite`
- `FeedbackVoteWrite`
- `FeedbackFollowWrite`
- `FeedbackCommentWrite`
- `FeedbackCategories`: Categories accepted by the feedback service.
- `FeedbackItemPage`: A bounded page of customer-visible feedback.
- `FeedbackSimilarIdeas`: Public duplicate suggestions; private reports are excluded.
- `FeedbackDetail`: Authorized feedback detail with comments and status history.
- `FeedbackChangelogPage`: A bounded page of actually published release notes.
- `QuoteDetail`: Authorized quote detail with minimal current notification processing; excludes job IDs, provider IDs, recipient data and private packets.
- `QuotePage`: A bounded page of currently authorized stored quotes.
- `MeterPayStatus`: Read-only Meter Pay readiness with safe setup guidance and no provider IDs, URLs or KYC values.
- `ActionLink`: Human continuation in Meter. Issuing a link never purchases, pays, refunds, or deletes anything.
- `ChangeRequestPage`: A page of the signed-in actor’s assistant changes, with an opaque continuation cursor.
- `Whoami`: Result of `whoami`: who is calling and what they may read.
- `RiderFleetPage`: Bookable fleets for a rider.
- `PlaceSearch`: Places matching a text search.
- `RideEstimate`: Prices for a ride. Books nothing and holds no money.
- `RideRequestWrite`: Preview or created rider booking.
- `RideStatus`: Rider view of one of their own rides.
- `RideChangeWrite`: Preview or applied change to a rider's booking.
- `RideDetailsWrite`: Preview or applied notes and flight number.
- `QuoteResponseWrite`: Preview or applied answer to a quote.
- `RideRatingWrite`: Preview or saved ride rating.
- `RideIssueReportWrite`: Preview or filed ride issue report.
- `RatingPrompt`: Which ride to rate, and the reasons a rating may carry.
- `BookingCancellationWrite`: Preview or confirmed booking cancellation.
- `Booking`: A booking (scheduled ride). No payment-provider ids, internal snapshots or dispatch internals.
- `BookingPage`: Result of list_bookings. Cursor pagination is by scheduled time.
- `BookingAuditLog`: Result of get_booking_audit_log.
