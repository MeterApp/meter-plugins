# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## BookingQuoteEstimate

Read-only booking price estimates with currency minor units and explicit limitations.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `fleet_id` | string\|null |  | everyone | Fleet being estimated, or null for your personal fare. |
| `timezone` | string |  | everyone | Pickup timezone resolved from coordinates. |
| `service_type` | enum |  | everyone | Requested ride product. Values: `POINT_TO_POINT`, `METERED`, `TIME`. |
| `estimates` | array |  | everyone | Estimates for eligible fleet options or one personal fare. |
| `estimates[].ride_option_id` | string\|null |  | everyone | Fleet ride option, or null for a personal fare. |
| `estimates[].name` | string |  | everyone | Ride option or personal fare display name. |
| `estimates[].capacity` | number\|null |  | everyone | Fleet option capacity; null for a personal fare. |
| `estimates[].recommended` | boolean |  | everyone | The first capacity-suitable option, matching estimate-v2. |
| `estimates[].passenger_count` | number |  | everyone | Effective passenger count after estimate-v2 normalization. |
| `estimates[].currency` | string |  | everyone | Currency code for all amounts. |
| `estimates[].total_unit_amount` | number\|null |  | everyone | Active estimate in currency minor units; null for rate-only metered service. |
| `estimates[].cash_unit_amount` | number\|null |  | everyone | Cash variant in currency minor units when calculated. |
| `estimates[].card_unit_amount` | number\|null |  | everyone | Card variant in currency minor units when calculated. |
| `estimates[].card_fee_unit_amount` | number\|null |  | everyone | Card processing fee in currency minor units when calculated. |
| `estimates[].distance_meters` | number\|null |  | everyone | Estimated distance; null when no route is priced. |
| `estimates[].duration_seconds` | number\|null |  | everyone | Estimated route or booked TIME duration in seconds. |
| `estimates[].settlement_mode` | enum |  | everyone | How the eventual booking fare settles; an estimate is not an accepted quote. Values: `fixed_quote`, `time_minimum_plus_overtime`, `metered_actuals`. |
| `estimates[].routing` | enum |  | everyone | Road estimate, approximation, or non-route pricing. Values: `road`, `route_with_gaps`, `straight_line`, `time`, `rate_only`. |
| `limitations` | array |  | everyone | Explicit limits: no booking, quote, reservation, discount, tip, or acknowledgement is created. |
## FeedbackSubmissionWrite

FeedbackSubmissionWrite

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
| `item` | object\|null |  | everyone | Customer-visible idea or private report, filtered by current access and moderation. |
| `item.id` | string |  | everyone | Opaque identifier of this record. |
| `item.reference` | string |  | everyone | Customer-facing feedback reference. |
| `item.type` | string |  | everyone | Record kind, preserving future values. |
| `item.slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `item.url` | string (optional) |  | everyone | Public idea address when supplied. |
| `item.title` | string |  | everyone | Complete customer-visible title. |
| `item.body` | string |  | everyone | Customer-visible text; null for a deleted comment. |
| `item.visibility` | object (optional) |  | everyone | Text visibility only; private screenshots and diagnostics retain separate authorization. |
| `item.visibility.scope` | string |  | everyone | Server-authorized text audience; public, fleet or reporter. Preserve future values. This never grants attachment or diagnostic access. |
| `item.visibility.label` | string |  | everyone | Localized explanation of who can read the text. |
| `item.language` | string (optional) |  | everyone | Submitted language when supplied. |
| `item.moderation_state` | string (optional) |  | everyone | Moderation state visible to this caller when supplied. |
| `item.category` | object |  | everyone | Localized category of the feedback. |
| `item.category.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `item.category.label` | string |  | everyone | Localized customer-facing label. |
| `item.status` | object |  | everyone | Current customer-visible status and its change timestamp. |
| `item.status.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `item.status.label` | string |  | everyone | Localized customer-facing label. |
| `item.status.changed_at` | string |  | everyone | Timestamp when the current status was reached. |
| `item.subject` | object (optional) |  | everyone | Private report subject, only when visible to the caller. |
| `item.subject.type` | string |  | everyone | Record kind, preserving future values. |
| `item.subject.id` | string (optional) |  | everyone | Opaque identifier of this record. |
| `item.subject.label` | string (optional) |  | everyone | Localized customer-facing label. |
| `item.subject.occurred_at` | string (optional) |  | everyone | Timestamp of the linked subject when supplied. |
| `item.subject.deep_link` | string (optional) |  | everyone | Authorized application link to the subject when supplied. |
| `item.author` | object |  | everyone | Privacy-filtered public author identity. |
| `item.author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `item.author.role` | string |  | everyone | Public role label, preserving future values. |
| `item.author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `item.counts` | object |  | everyone | Current engagement counts. |
| `item.counts.votes` | number |  | everyone | Current vote count. |
| `item.counts.comments` | number |  | everyone | Current visible comment count. |
| `item.viewer` | object |  | everyone | Current caller interactions and permissions. |
| `item.viewer.has_voted` | boolean |  | everyone | Whether the caller currently votes on this idea. |
| `item.viewer.is_following` | boolean |  | everyone | Whether the caller currently follows updates. |
| `item.viewer.can_vote` | boolean |  | everyone | Whether the caller may vote under current access and moderation rules. |
| `item.viewer.can_comment` | boolean |  | everyone | Whether the caller may comment under current access and moderation rules. |
| `item.viewer.can_delete` | boolean |  | everyone | Whether the caller may withdraw this item. |
| `item.availability` | array |  | everyone | Verified per-platform availability. |
| `item.availability[].platform` | string |  | everyone | Target platform, preserving future values. |
| `item.availability[].state` | string |  | everyone | Availability or attachment state, preserving future values. |
| `item.availability[].fixed_in_version` | string (optional) |  | everyone | Verified release version when supplied. |
| `item.availability[].available_at` | string (optional) |  | everyone | Release availability timestamp when supplied. |
| `item.merged_into` | object (optional) |  | everyone | Visible canonical destination when this item was merged. |
| `item.merged_into.id` | string |  | everyone | Opaque identifier of this record. |
| `item.merged_into.slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `item.merged_into.title` | string (optional) |  | everyone | Complete customer-visible title. |
| `item.device_details` | object (optional) |  | everyone | Submitted device details, visible only to the report author. |
| `item.device_details.platform` | string (optional) |  | everyone | Target platform, preserving future values. |
| `item.device_details.app_version` | string (optional) |  | everyone | Submitted application version, visible only under feedback access rules. |
| `item.device_details.os_version` | string (optional) |  | everyone | Submitted operating-system version, visible only under feedback access rules. |
| `item.device_details.device_model` | string (optional) |  | everyone | Submitted device model, visible only under feedback access rules. |
| `item.attachments` | array |  | everyone | Attachments authorized for this caller. |
| `item.attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `item.attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `item.attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `item.attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `item.attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `item.attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `item.attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
| `item.created_at` | string |  | everyone | Creation timestamp. |
| `item.updated_at` | string |  | everyone | Last update timestamp. |
## FeedbackVoteWrite

FeedbackVoteWrite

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
| `vote` | object\|null |  | everyone | Committed vote and following state for an authorized public idea. |
| `vote.item_id` | string |  | everyone | Public idea identifier. |
| `vote.voted` | boolean |  | everyone | The caller's committed vote state. |
| `vote.vote_count` | number |  | everyone | Total votes at commit. |
| `vote.is_following` | boolean |  | everyone | The caller's following state at commit. |
## FeedbackFollowWrite

FeedbackFollowWrite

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
| `follow` | object\|null |  | everyone | Committed following state for an authorized feedback item. |
| `follow.item_id` | string |  | everyone | Authorized feedback identifier. |
| `follow.following` | boolean |  | everyone | The caller's committed following state. |
## FeedbackCommentWrite

FeedbackCommentWrite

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
| `comment` | object\|null |  | everyone | Customer-visible comment with privacy-filtered author and authorized attachments. |
| `comment.id` | string |  | everyone | Opaque identifier of this record. |
| `comment.body` | string\|null |  | everyone | Customer-visible text; null for a deleted comment. |
| `comment.author` | object |  | everyone | Privacy-filtered public author identity. |
| `comment.author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `comment.author.role` | string |  | everyone | Public role label, preserving future values. |
| `comment.author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `comment.created_at` | string |  | everyone | Creation timestamp. |
| `comment.updated_at` | string |  | everyone | Last update timestamp. |
| `comment.edited_at` | string (optional) |  | everyone | Comment edit timestamp when supplied. |
| `comment.deleted_at` | string (optional) |  | everyone | Comment deletion timestamp when supplied. |
| `comment.attachments` | array |  | everyone | Attachments authorized for this caller. |
| `comment.attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `comment.attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `comment.attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `comment.attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `comment.attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `comment.attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `comment.attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
## FeedbackCategories

Categories accepted by the feedback service.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Available report and idea categories. |
| `items[].key` | string |  | everyone | Stable submission category id. |
| `items[].label` | string |  | everyone | Localized category label. |
## FeedbackItemPage

A bounded page of customer-visible feedback.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Feedback records visible to the caller. |
| `items[].id` | string |  | everyone | Opaque identifier of this record. |
| `items[].reference` | string |  | everyone | Customer-facing feedback reference. |
| `items[].type` | string |  | everyone | Record kind, preserving future values. |
| `items[].slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `items[].url` | string (optional) |  | everyone | Public idea address when supplied. |
| `items[].title` | string |  | everyone | Complete customer-visible title. |
| `items[].body` | string |  | everyone | Customer-visible text; null for a deleted comment. |
| `items[].visibility` | object (optional) |  | everyone | Text visibility only; private screenshots and diagnostics retain separate authorization. |
| `items[].visibility.scope` | string |  | everyone | Server-authorized text audience; public, fleet or reporter. Preserve future values. This never grants attachment or diagnostic access. |
| `items[].visibility.label` | string |  | everyone | Localized explanation of who can read the text. |
| `items[].language` | string (optional) |  | everyone | Submitted language when supplied. |
| `items[].moderation_state` | string (optional) |  | everyone | Moderation state visible to this caller when supplied. |
| `items[].category` | object |  | everyone | Localized category of the feedback. |
| `items[].category.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `items[].category.label` | string |  | everyone | Localized customer-facing label. |
| `items[].status` | object |  | everyone | Current customer-visible status and its change timestamp. |
| `items[].status.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `items[].status.label` | string |  | everyone | Localized customer-facing label. |
| `items[].status.changed_at` | string |  | everyone | Timestamp when the current status was reached. |
| `items[].subject` | object (optional) |  | everyone | Private report subject, only when visible to the caller. |
| `items[].subject.type` | string |  | everyone | Record kind, preserving future values. |
| `items[].subject.id` | string (optional) |  | everyone | Opaque identifier of this record. |
| `items[].subject.label` | string (optional) |  | everyone | Localized customer-facing label. |
| `items[].subject.occurred_at` | string (optional) |  | everyone | Timestamp of the linked subject when supplied. |
| `items[].subject.deep_link` | string (optional) |  | everyone | Authorized application link to the subject when supplied. |
| `items[].author` | object |  | everyone | Privacy-filtered public author identity. |
| `items[].author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `items[].author.role` | string |  | everyone | Public role label, preserving future values. |
| `items[].author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `items[].counts` | object |  | everyone | Current engagement counts. |
| `items[].counts.votes` | number |  | everyone | Current vote count. |
| `items[].counts.comments` | number |  | everyone | Current visible comment count. |
| `items[].viewer` | object |  | everyone | Current caller interactions and permissions. |
| `items[].viewer.has_voted` | boolean |  | everyone | Whether the caller currently votes on this idea. |
| `items[].viewer.is_following` | boolean |  | everyone | Whether the caller currently follows updates. |
| `items[].viewer.can_vote` | boolean |  | everyone | Whether the caller may vote under current access and moderation rules. |
| `items[].viewer.can_comment` | boolean |  | everyone | Whether the caller may comment under current access and moderation rules. |
| `items[].viewer.can_delete` | boolean |  | everyone | Whether the caller may withdraw this item. |
| `items[].availability` | array |  | everyone | Verified per-platform availability. |
| `items[].availability[].platform` | string |  | everyone | Target platform, preserving future values. |
| `items[].availability[].state` | string |  | everyone | Availability or attachment state, preserving future values. |
| `items[].availability[].fixed_in_version` | string (optional) |  | everyone | Verified release version when supplied. |
| `items[].availability[].available_at` | string (optional) |  | everyone | Release availability timestamp when supplied. |
| `items[].merged_into` | object (optional) |  | everyone | Visible canonical destination when this item was merged. |
| `items[].merged_into.id` | string |  | everyone | Opaque identifier of this record. |
| `items[].merged_into.slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `items[].merged_into.title` | string (optional) |  | everyone | Complete customer-visible title. |
| `items[].device_details` | object (optional) |  | everyone | Submitted device details, visible only to the report author. |
| `items[].device_details.platform` | string (optional) |  | everyone | Target platform, preserving future values. |
| `items[].device_details.app_version` | string (optional) |  | everyone | Submitted application version, visible only under feedback access rules. |
| `items[].device_details.os_version` | string (optional) |  | everyone | Submitted operating-system version, visible only under feedback access rules. |
| `items[].device_details.device_model` | string (optional) |  | everyone | Submitted device model, visible only under feedback access rules. |
| `items[].attachments` | array |  | everyone | Attachments authorized for this caller. |
| `items[].attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `items[].attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `items[].attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `items[].attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `items[].attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `items[].attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `items[].attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
| `items[].created_at` | string |  | everyone | Creation timestamp. |
| `items[].updated_at` | string |  | everyone | Last update timestamp. |
| `next_cursor` | string\|null |  | everyone | Opaque continuation cursor, or null at the end. |
