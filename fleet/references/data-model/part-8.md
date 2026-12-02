# Meter data-model reference

Generated from the `@meterapp/meter-sdk` catalog and DTO schemas; do not edit by hand. See the [reference index](../data-model.md) for all definitions.

## FeedbackSimilarIdeas

Public duplicate suggestions; private reports are excluded.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `items` | array |  | everyone | Up to five visible public ideas matching the supplied text. |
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
## FeedbackDetail

Authorized feedback detail with comments and status history.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `item` | object |  | everyone | Feedback record authorized for the caller. |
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
| `comments` | array |  | everyone | Visible comments under the customer API's bounded history rules. |
| `comments[].id` | string |  | everyone | Opaque identifier of this record. |
| `comments[].body` | string\|null |  | everyone | Customer-visible text; null for a deleted comment. |
| `comments[].author` | object |  | everyone | Privacy-filtered public author identity. |
| `comments[].author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `comments[].author.role` | string |  | everyone | Public role label, preserving future values. |
| `comments[].author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `comments[].created_at` | string |  | everyone | Creation timestamp. |
| `comments[].updated_at` | string |  | everyone | Last update timestamp. |
| `comments[].edited_at` | string (optional) |  | everyone | Comment edit timestamp when supplied. |
| `comments[].deleted_at` | string (optional) |  | everyone | Comment deletion timestamp when supplied. |
| `comments[].attachments` | array |  | everyone | Attachments authorized for this caller. |
| `comments[].attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `comments[].attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `comments[].attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `comments[].attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `comments[].attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `comments[].attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `comments[].attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
| `status_events` | array |  | everyone | Customer-visible status history without staff evidence. |
| `status_events[].id` | string |  | everyone | Opaque identifier of this record. |
| `status_events[].type` | string |  | everyone | Record kind, preserving future values. |
| `status_events[].from_status` | string (optional) |  | everyone | Previous status id when supplied. |
| `status_events[].to_status` | string (optional) |  | everyone | New status id when supplied. |
| `status_events[].public_note` | string (optional) |  | everyone | Customer-visible status note when supplied. |
| `status_events[].platform` | string (optional) |  | everyone | Target platform, preserving future values. |
| `status_events[].created_at` | string |  | everyone | Creation timestamp. |
## FeedbackChangelogEntry

Published release notes without author identities or private feedback links.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Published changelog entry identifier. |
| `slug` | string |  | everyone | Public changelog address segment. |
| `title` | string |  | everyone | Complete public release title. |
| `body` | string |  | everyone | Complete public release description. |
| `platforms` | array |  | everyone | Platforms covered by this release. |
| `published_at` | string |  | everyone | Actual publication timestamp. |
## FeedbackChangelogPage

A bounded page of actually published release notes.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `entries` | array |  | everyone | Published release notes, newest first. |
| `entries[].id` | string |  | everyone | Published changelog entry identifier. |
| `entries[].slug` | string |  | everyone | Public changelog address segment. |
| `entries[].title` | string |  | everyone | Complete public release title. |
| `entries[].body` | string |  | everyone | Complete public release description. |
| `entries[].platforms` | array |  | everyone | Platforms covered by this release. |
| `entries[].published_at` | string |  | everyone | Actual publication timestamp. |
| `next_cursor` | string\|null |  | everyone | Opaque public continuation cursor, or null at the end. |
## FeedbackItem

Customer-visible idea or private report, filtered by current access and moderation.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Opaque identifier of this record. |
| `reference` | string |  | everyone | Customer-facing feedback reference. |
| `type` | string |  | everyone | Record kind, preserving future values. |
| `slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `url` | string (optional) |  | everyone | Public idea address when supplied. |
| `title` | string |  | everyone | Complete customer-visible title. |
| `body` | string |  | everyone | Customer-visible text; null for a deleted comment. |
| `visibility` | object (optional) |  | everyone | Text visibility only; private screenshots and diagnostics retain separate authorization. |
| `visibility.scope` | string |  | everyone | Server-authorized text audience; public, fleet or reporter. Preserve future values. This never grants attachment or diagnostic access. |
| `visibility.label` | string |  | everyone | Localized explanation of who can read the text. |
| `language` | string (optional) |  | everyone | Submitted language when supplied. |
| `moderation_state` | string (optional) |  | everyone | Moderation state visible to this caller when supplied. |
| `category` | object |  | everyone | Localized category of the feedback. |
| `category.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `category.label` | string |  | everyone | Localized customer-facing label. |
| `status` | object |  | everyone | Current customer-visible status and its change timestamp. |
| `status.key` | string |  | everyone | Stable category or status id, preserving future values. |
| `status.label` | string |  | everyone | Localized customer-facing label. |
| `status.changed_at` | string |  | everyone | Timestamp when the current status was reached. |
| `subject` | object (optional) |  | everyone | Private report subject, only when visible to the caller. |
| `subject.type` | string |  | everyone | Record kind, preserving future values. |
| `subject.id` | string (optional) |  | everyone | Opaque identifier of this record. |
| `subject.label` | string (optional) |  | everyone | Localized customer-facing label. |
| `subject.occurred_at` | string (optional) |  | everyone | Timestamp of the linked subject when supplied. |
| `subject.deep_link` | string (optional) |  | everyone | Authorized application link to the subject when supplied. |
| `author` | object |  | everyone | Privacy-filtered public author identity. |
| `author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `author.role` | string |  | everyone | Public role label, preserving future values. |
| `author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `counts` | object |  | everyone | Current engagement counts. |
| `counts.votes` | number |  | everyone | Current vote count. |
| `counts.comments` | number |  | everyone | Current visible comment count. |
| `viewer` | object |  | everyone | Current caller interactions and permissions. |
| `viewer.has_voted` | boolean |  | everyone | Whether the caller currently votes on this idea. |
| `viewer.is_following` | boolean |  | everyone | Whether the caller currently follows updates. |
| `viewer.can_vote` | boolean |  | everyone | Whether the caller may vote under current access and moderation rules. |
| `viewer.can_comment` | boolean |  | everyone | Whether the caller may comment under current access and moderation rules. |
| `viewer.can_delete` | boolean |  | everyone | Whether the caller may withdraw this item. |
| `availability` | array |  | everyone | Verified per-platform availability. |
| `availability[].platform` | string |  | everyone | Target platform, preserving future values. |
| `availability[].state` | string |  | everyone | Availability or attachment state, preserving future values. |
| `availability[].fixed_in_version` | string (optional) |  | everyone | Verified release version when supplied. |
| `availability[].available_at` | string (optional) |  | everyone | Release availability timestamp when supplied. |
| `merged_into` | object (optional) |  | everyone | Visible canonical destination when this item was merged. |
| `merged_into.id` | string |  | everyone | Opaque identifier of this record. |
| `merged_into.slug` | string (optional) |  | everyone | Public idea URL segment when supplied. |
| `merged_into.title` | string (optional) |  | everyone | Complete customer-visible title. |
| `device_details` | object (optional) |  | everyone | Submitted device details, visible only to the report author. |
| `device_details.platform` | string (optional) |  | everyone | Target platform, preserving future values. |
| `device_details.app_version` | string (optional) |  | everyone | Submitted application version, visible only under feedback access rules. |
| `device_details.os_version` | string (optional) |  | everyone | Submitted operating-system version, visible only under feedback access rules. |
| `device_details.device_model` | string (optional) |  | everyone | Submitted device model, visible only under feedback access rules. |
| `attachments` | array |  | everyone | Attachments authorized for this caller. |
| `attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
| `created_at` | string |  | everyone | Creation timestamp. |
| `updated_at` | string |  | everyone | Last update timestamp. |
## FeedbackComment

Customer-visible comment with privacy-filtered author and authorized attachments.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Opaque identifier of this record. |
| `body` | string\|null |  | everyone | Customer-visible text; null for a deleted comment. |
| `author` | object |  | everyone | Privacy-filtered public author identity. |
| `author.display_name` | string (optional) |  | everyone | Privacy-filtered first name, or Meter team for staff; omitted when unavailable. |
| `author.role` | string |  | everyone | Public role label, preserving future values. |
| `author.is_viewer` | boolean |  | everyone | Whether this author is the verified caller. |
| `created_at` | string |  | everyone | Creation timestamp. |
| `updated_at` | string |  | everyone | Last update timestamp. |
| `edited_at` | string (optional) |  | everyone | Comment edit timestamp when supplied. |
| `deleted_at` | string (optional) |  | everyone | Comment deletion timestamp when supplied. |
| `attachments` | array |  | everyone | Attachments authorized for this caller. |
| `attachments[].id` | string |  | everyone | Opaque identifier of this record. |
| `attachments[].status` | string |  | everyone | Attachment processing status, preserving future values. |
| `attachments[].content_type` | string |  | everyone | Stored attachment media type. |
| `attachments[].width` | number (optional) |  | everyone | Image width in pixels when available. |
| `attachments[].height` | number (optional) |  | everyone | Image height in pixels when available. |
| `attachments[].download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `attachments[].download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
## FeedbackStatusEvent

Customer-visible feedback history event, without internal evidence or staff notes.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Opaque identifier of this record. |
| `type` | string |  | everyone | Record kind, preserving future values. |
| `from_status` | string (optional) |  | everyone | Previous status id when supplied. |
| `to_status` | string (optional) |  | everyone | New status id when supplied. |
| `public_note` | string (optional) |  | everyone | Customer-visible status note when supplied. |
| `platform` | string (optional) |  | everyone | Target platform, preserving future values. |
| `created_at` | string |  | everyone | Creation timestamp. |
## FeedbackAvailability

Verified availability for one target platform.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `platform` | string |  | everyone | Target platform, preserving future values. |
| `state` | string |  | everyone | Availability or attachment state, preserving future values. |
| `fixed_in_version` | string (optional) |  | everyone | Verified release version when supplied. |
| `available_at` | string (optional) |  | everyone | Release availability timestamp when supplied. |
## FeedbackAttachment

Authorized attachment metadata and any short-lived download address.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Opaque identifier of this record. |
| `status` | string |  | everyone | Attachment processing status, preserving future values. |
| `content_type` | string |  | everyone | Stored attachment media type. |
| `width` | number (optional) |  | everyone | Image width in pixels when available. |
| `height` | number (optional) |  | everyone | Image height in pixels when available. |
| `download_url` | string (optional) |  | everyone | Short-lived attachment URL authorized for this caller. |
| `download_url_expires_at` | string (optional) |  | everyone | Expiry timestamp of the authorized attachment URL. |
## BookingBlock

One dated block or indefinite pause on a booking calendar.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `id` | string |  | everyone | Block ID for editing or removing the block. |
| `starts_at` | string |  | everyone | Start instant with timezone offset. |
| `ends_at` | string\|null |  | everyone | Exclusive end instant, or null when bookings are paused indefinitely. |
| `all_day` | boolean |  | everyone | Whether the block spans full days in its timezone. |
| `timezone` | string |  | everyone | IANA timezone the block was entered in. |
| `note` | string\|null |  | everyone | Private calendar note. |
## BookingBlockList

Booking blocks on the selected calendar.

| Field | Type | Unit | Visible to | Description |
| --- | --- | --- | --- | --- |
| `blocks` | array |  | everyone | Blocks intersecting the requested date range. |
| `blocks[].id` | string |  | everyone | Block ID for editing or removing the block. |
| `blocks[].starts_at` | string |  | everyone | Start instant with timezone offset. |
| `blocks[].ends_at` | string\|null |  | everyone | Exclusive end instant, or null when bookings are paused indefinitely. |
| `blocks[].all_day` | boolean |  | everyone | Whether the block spans full days in its timezone. |
| `blocks[].timezone` | string |  | everyone | IANA timezone the block was entered in. |
| `blocks[].note` | string\|null |  | everyone | Private calendar note. |
| `has_more` | boolean |  | everyone | Whether a narrower date range is needed to see all results. |
## BookingBlockWrite

Result of saving or removing a booking block.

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
| `block` | object |  | everyone | One dated block or indefinite pause on a booking calendar. |
| `block.id` | string |  | everyone | Block ID for editing or removing the block. |
| `block.starts_at` | string |  | everyone | Start instant with timezone offset. |
| `block.ends_at` | string\|null |  | everyone | Exclusive end instant, or null when bookings are paused indefinitely. |
| `block.all_day` | boolean |  | everyone | Whether the block spans full days in its timezone. |
| `block.timezone` | string |  | everyone | IANA timezone the block was entered in. |
| `block.note` | string\|null |  | everyone | Private calendar note. |
