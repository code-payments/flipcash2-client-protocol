# Changelog

Contract changes from a consumer's point of view: what appeared, what changed shape, and what breaks
if you upgrade. Field and enum renumbering matters more than its diff size suggests, so it gets
called out explicitly even when nothing else did.

`publish.yml` reads the section matching the version it is publishing and uses it as the GitHub
release notes, so a version with no entry here does not release. Write the entry in the same PR that
syncs the contract, while the diff is still in front of you.

## 0.32.0

Synced to [`flipcash2-protobuf-api@b8ef590f`](https://github.com/code-payments/flipcash2-protobuf-api/commit/b8ef590f7080a8335a06f09504c8f6071ff9f2d4),
picking up [#179](https://github.com/code-payments/flipcash2-protobuf-api/pull/179).

Payment requests can now be made in a DM, as a collection only. Nothing existing was removed or
renumbered, and the upgrade needs no code change, but a client that does not know the new arms
renders a DM request as unsupported.

### Added

- `DmPaymentRequest` (`chat_id`, plus a `type` oneof holding a `Collection`). It is a new arm of
  `PaymentRequestMetadata.kind` (`dm = 11`) and of `CreatePaymentRequestRequest.kind` (`dm = 3`).
  The other member of the DM is the only one who can pay it, once; it stays OPEN after that.
- `EncryptedPaymentRequestText.Scheme.X25519_XCHACHA20POLY1305 = 2`, appended after
  `CHAT_KEY_XCHACHA20POLY1305 = 1`, and now accepted by validation. A DM request's text, when set,
  must use it, and plaintext text in a DM is refused. A private group still takes only scheme 1.
- `CreatePaymentRequest` reuses existing results for the DM cases, with no new codes: `DENIED` (the
  caller is not a member, the DM is the team account's, or the DM does not exist, since a request
  never opens a DM), `CHAT_NOT_SUPPORTED` (the kind and the chat do not match), and
  `ENCRYPTION_NOT_ALLOWED` / `ENCRYPTION_REQUIRED` (the text's scheme or plaintext does not fit the chat).
- `GetChatPaymentRequests` now accepts a DM and lists its requests to its two members.

### Changed

- Comments in the messaging, intent and activity models now say a payment request's cash and widget
  messages can live in a DM. A DM request's payment carries no return offer.

## 0.31.0

Synced to [`flipcash2-protobuf-api@7c3c8eb6`](https://github.com/code-payments/flipcash2-protobuf-api/commit/7c3c8eb6a8953a1513a4d0d6c88735b385eea1ab),
picking up [#177](https://github.com/code-payments/flipcash2-protobuf-api/pull/177).

Adds one RPC that advances up to 100 pointers in a single call. Nothing existing changed, nothing was
renumbered, and the upgrade needs no code change.

### Added

- `Messaging.BatchAdvancePointer`, taking `BatchAdvancePointerRequest` with 1-100 `Advance` entries.
  Each entry is a `chat_id`, a `pointer_type` (`DELIVERED` or `READ` only), and a `new_value`.
- `BatchAdvancePointerResponse`: `result` (`OK`) and `results`, one `AdvancePointerResponse.Result`
  per advance in request order, set only when `result` is `OK`.
- Advances apply independently, not atomically, and are safe to retry. One request may name a chat
  twice (`DELIVERED` and `READ`) or the same pointer twice, in which case the higher value wins.

## 0.30.0

Synced to [`flipcash2-protobuf-api@174446e4`](https://github.com/code-payments/flipcash2-protobuf-api/commit/174446e4706fad66e292458d11b29a89662414cb),
picking up [#173](https://github.com/code-payments/flipcash2-protobuf-api/pull/173),
[#174](https://github.com/code-payments/flipcash2-protobuf-api/pull/174),
[#175](https://github.com/code-payments/flipcash2-protobuf-api/pull/175) and
[#176](https://github.com/code-payments/flipcash2-protobuf-api/pull/176).

Adds a fee-free way to open a DM, a batch profile read, and two fields that let a client match its
sends and count unread messages without extra reads. The wire format is compatible and nothing was
renumbered. The one shape change that breaks code is a new oneof case on `StartChatRequest`.

### Breaking

- **Exhaustive switches over `StartChatRequest.parameters` break:** a new `dm` case (field 3,
  `DmChatParameters`). Swift's generated `OneOf_Parameters` enum is where this bites; Kotlin code
  with an `else` branch compiles unchanged.

### Added

- **`StartChatRequest.DmChatParameters { recipient, roster_proof }`.** Opens the DM between the
  caller and `recipient` without paying the recipient's DM fee, when both are members of the private
  group `roster_proof`. Call it only when the user sends their first message, then send that message
  with `SendMessage` into the returned chat: an opened DM shows in both feeds straight away, and
  opening it publishes no event and sends no push. `DENIED` for the caller or the Flipcash team
  account, and when `roster_proof` is not a private group both belong to. A DM that already exists
  is returned with `OK` without checking `roster_proof`.
- **`Profile.GetProfiles`**, for up to 100 users per call. Profiles come back once per user, in the
  order the request first names them, and a user the server doesn't know is left out. Each carries
  only `user_id`, `display_name`, `username`, `profile_picture`, `join_ts` and
  `flipcard_customization`; everything else, the caller's own private fields included, is still read
  with `GetProfile`. `Result` has only `OK`.
- **`Message.client_message_id`** (field 10), the ID the sender's client sent the message with, on
  every copy of it: the `SendMessage` response, events, `GetMessages` and `GetDelta` pages, pushes.
  Unset on server-written messages (cash, system, Flipcash team), on messages sent before this field
  existed, and on redacted copies. It is not unique, so match it only against your own pending sends,
  by `sender_id` and value.
- **`Pointer.unread_seq`** (field 5), a new `UnreadSequence { value }`: the `unread_seq` of the
  message the pointer is at. Set only on READ pointers the server recorded it for, so absent is
  common and is not the same as `0`, which is a real value. When it is set, a chat's unread count is
  the latest message's `unread_seq` minus this, with no fetch of the message at the pointer. Keep
  `value` and `unread_seq` from the same `Pointer`: a copy with a higher `value` and no `unread_seq`
  clears the one held.

### Changed

- **`StartChatRequest.idempotency_key` is no longer marked required.** The server still rejects a
  `public_group` or `private_group` request without one as `INVALID_ARGUMENT`; only `dm` may omit it.
  The generated validators no longer catch a missing key before the call.
- **`SendMessageResponse.Result.DENIED` also covers a `client_message_id` already carried by another
  sender's message in the chat.** Generate a fresh random ID for every new send and reuse it only to
  retry that send. The server answers a retry with the original message for at least 30 days.
- **`Member.pointers` is now carried on the viewer's own entry in a group's `Metadata.members`.**
  Before, a group member's pointers were never carried. No other `Member` a group returns has them,
  `GetRoster` pages included.

Nothing else existing changed.

## 0.29.0

Synced to [`flipcash2-protobuf-api@a17c9abe`](https://github.com/code-payments/flipcash2-protobuf-api/commit/a17c9abeaaab038619c94b3e046a405c711ea46a),
picking up [#172](https://github.com/code-payments/flipcash2-protobuf-api/pull/172).

Adds per-user chat archiving to the Chat service. The wire format is compatible and nothing was
renumbered, but two new oneof cases on the event stream break exhaustive switches. A client that
never archives sees no behaviour change.

### Breaking

- **Exhaustive switches over the event stream's oneofs break:** `StreamEventsRequest.type` (new
  `follow_archive`, field 3) and `StreamEventsResponse.type` (new `follow_archive_ack`, field 4).
  Swift's generated enums are where this bites. Kotlin code with an `else` branch compiles
  unchanged, and will silently drop the ack.

### Added

- **`ArchiveChat` and `UnarchiveChat`**, for DMs and groups. Both return `Result { OK, DENIED,
  NOT_FOUND }` and the caller's `ViewerState` after the write. `UnarchiveChatResponse` also returns
  the chat's `Metadata` (field 3). Either call on a chat already in that state is a no-op that
  returns the current state.
- **`ViewerState.Settings.archive`** (field 2), a new `ArchiveState { archived_at }`. Present if and
  only if the viewer archived the chat, independent of mute, and versioned with the rest of
  `ViewerState`. Other devices learn of changes through `MetadataUpdate.ViewerStateChanged`.
- **`ChatFolder { INBOX = 0, ARCHIVED = 1 }`**, and a `folder` field on `GetDmChatFeedRequest`
  (field 3) and `GetGroupChatFeedRequest` (field 2). Unset is `INBOX`. A paging token is only valid
  for the folder it was minted for.
- **`StreamEventsRequest.FollowArchive { follow, seq }`** and
  **`StreamEventsResponse.FollowArchiveAck { seq }`**. A user stream doesn't carry archived groups'
  updates unless it follows the archive. Each stream starts not following, so a client still in the
  archive after reconnecting sends `FollowArchive` again after `Params`. Read the `ARCHIVED` group
  feed only after the ack.

### What an archive does on the server

These are behaviours rather than shapes, and they differ from mute:

- **No push is sent for an archived chat**, flagged or not, and it moves no badge. A client can't
  let mentions or replies through, because those pushes never arrive.
- **Feeds return only the requested folder.** A client that syncs only `INBOX` no longer sees its
  archived chats in that read. Code that prunes local chats missing from a full feed read will
  delete them.
- **An archived group is quiet on the stream** apart from updates addressed to the viewer, such as
  their own `ViewerStateChanged` and `MemberLeft`, unless the stream follows the archive. Nothing
  it missed is replayed: after `UnarchiveChat`, catch up on messages through
  `messaging.v1.Messaging.GetDelta`. Archived DMs stream as before.
- **Leaving a chat or being banned ends the archive**, and a return starts in `INBOX`. Only
  `UnarchiveChat` ends it otherwise. No message, mention or payment moves a chat back.

## 0.28.0

Synced to [`flipcash2-protobuf-api@4bdb5739`](https://github.com/code-payments/flipcash2-protobuf-api/commit/4bdb573973c5a74d63f1a894e0083fb9c932478d),
picking up [#171](https://github.com/code-payments/flipcash2-protobuf-api/pull/171).

The upgrade may not compile unchanged. `paymentrequest.v1.PaidShare` is renamed to `Paid`, and new
oneof cases and an enum value break any `switch` or `when` over them that has no default. The wire
format is compatible. Some existing behaviour also changed in ways a client that only renders splits
will still see.

### Breaking

- **`paymentrequest.v1.PaidShare` is now `paymentrequest.v1.Paid`.** Its fields and `Share.paid`
  (field 3) are unchanged, so the wire format is compatible, but every reference to the generated
  `PaidShare` type has to be renamed. `Paid` is also what `Payer.status` holds once a payer has paid.
- **Exhaustive switches over these break:** `GroupChatPaymentRequest.type` (new `collection`),
  `PaymentRequestUpdate.Update.kind` (new `payer_update` and `payer_summary_update`) and
  `CreatePaymentRequestResponse.Result` (new `INVALID_AMOUNT`). Swift's generated enums are where this
  bites: the iOS app had three such switches. Kotlin code that reads the oneof through `has…()` or
  has an `else` branch compiles unchanged.

### Added

- **Collections**, a second request type next to `Split`: a fixed amount collected once from each
  member of the group, with no cap on how many contribute.
  - `GroupChatPaymentRequest.collection` (field 3), a new `Collection` message: optional `text`,
    `currency`, optional `ends_at`, and a required `payment_amount` oneof whose only arm today is
    `FixedAmount fixed` (field 5).
  - A client renders a request type it does not know as unsupported.
- **Payers**, one view of who owes what across both request types.
  - New `Payer`: `user_id`, `native_amount_due`, `native_amount_paid`, and a `status` oneof of
    `Unpaid` or `Paid`.
  - New `PayerSummary`: `payer_count`, `paid_count`, `native_amount_due`, `native_amount_paid`.
  - `PaymentRequestMetadata.payer_summary` (field 7).
  - `GetPaymentRequestResponse.caller_payer` (field 4): the caller's own `Payer`, when they have a
    part in the request.
- **`PaymentRequest.GetPaymentIntentId`**: the intent ID the caller's payment into a request must use.
  Results are `OK`, `DENIED`, `NOT_FOUND`, `NOT_OPEN`, `NOT_A_PAYER` and `ALREADY_PAID`. It is the
  only source of a collection's intent ID, and clients call it when the user starts to pay.
- **`PaymentRequest.GetPayers`**: pages a request's payers by `Section` (`UNPAID` or `PAID`), up to
  100 per page, with `paging_token`, `has_more` and the request's `version`. Results are `OK`,
  `DENIED` and `NOT_FOUND`.
- **`PaymentRequestUpdate`** gains `payer_update` (field 3, a `Payer`) and `payer_summary_update`
  (field 4, a `PayerSummary`).
- **`CreatePaymentRequestResponse.Result.INVALID_AMOUNT = 9`**, appended after `TEXT_MODERATED`.

### Changed

- **Payments are now announced.** A payment into a request posts a `PaymentRequestUpdate`. Before,
  no event announced it and clients had to refetch the request.
- **A request may have no `ends_at`**, which only a collection can have today. Such a request never
  expires, so a client that treats an `OPEN` request past its `ends_at` as `EXPIRED` must treat a
  missing one as never expiring.
- **`GetChatPaymentRequests` no longer lists every request.** An `OPEN` request with no `ends_at` is
  in neither section: it is reached only from its widget message until it is closed, and then it is
  listed in `RESOLVED`.
- **`GetPaymentRequestResponse.payment_intent_id` is legacy.** It is still set for an unpaid share of a
  split and never set for a collection. New clients should call `GetPaymentIntentId`.
- **Request text is optional.** `Split.text` is no longer required, and `PaymentRequestText.title`
  lost its minimum length. A request with no title or description leaves `text` unset.
- **`messaging.v1.CashContent.payment_request_id`** is now also set on the cash message posted for a
  contribution to a collection.
- Swift: swift-protobuf moved heap storage between messages as their sizes changed.
  `Flipcash_Paymentrequest_V1_PaymentRequestMetadata` now keeps its fields in heap storage and is
  `@unchecked Sendable`. `PaymentRequestUpdate`, `CreatePaymentRequestResponse`,
  `GetPaymentRequestResponse`, `ClosePaymentRequestResponse` and `MarkPaidResponse` no longer do and
  are plain `Sendable`. Their APIs are the same.

### Unchanged

Nothing was renumbered. `INVALID_AMOUNT` is appended to the end of its enum, and every new field
takes a new number. No service, RPC, message or enum case was removed.

## 0.27.0

Synced to [`flipcash2-protobuf-api@0d1bf2cb`](https://github.com/code-payments/flipcash2-protobuf-api/commit/0d1bf2cb56962c6ac1cad42d890d9b85650286c3),
picking up [#166](https://github.com/code-payments/flipcash2-protobuf-api/pull/166), [#167](https://github.com/code-payments/flipcash2-protobuf-api/pull/167),
[#168](https://github.com/code-payments/flipcash2-protobuf-api/pull/168), [#169](https://github.com/code-payments/flipcash2-protobuf-api/pull/169) (docs only) and
[#170](https://github.com/code-payments/flipcash2-protobuf-api/pull/170).

Everything is additive, so the upgrade compiles without changes. One addition comes with a deadline:
moderation requests now name a content kind, and the server will stop accepting requests without one
once legacy clients are gone.

### Added

- **Moderation content kind** (code-payments/flipcash2-protobuf-api#167):
  - New enum `moderation.v1.ContentKind`: `UNKNOWN_CONTENT_KIND`, `CURRENCY_NAME`,
    `CURRENCY_SYMBOL`, `CURRENCY_DESCRIPTION` and `CURRENCY_ICON`.
  - `kind` on `ModerateTextRequest` (field 3) and `ModerateImageRequest` (field 3). Text accepts the
    name, symbol and description kinds, and images accept `CURRENCY_ICON`.
  - `ModerationAttestation.kind` (field 6). An attestation is valid only for the kind it names.
  - Text over the kind's maximum length (32 bytes for a name, 8 for a symbol) is refused as invalid.
  - `UNKNOWN_CONTENT_KIND`, which is what an unset `kind` sends, is for legacy clients. Its
    attestations are accepted for any kind during a transition period, then for none, so new clients
    must always set a kind.
  - `kind` is part of the signed request, so set it before signing.
- **`EmailVerification.LinkUnverified`** (code-payments/flipcash2-protobuf-api#170): links an email address without
  sending a code.
  - A different address replaces any linked before, including a verified one, and is linked as
    unverified.
  - An unverified address satisfies nothing that requires a verified one, such as `GetJwt`'s
    `EMAIL_VERIFICATION_REQUIRED`.
  - Returns `OK` or `DENIED`.
- **`UserProfile.is_email_address_verified`** (field 14): whether the linked email was verified with a
  code rather than linked through `LinkUnverified`. It is returned only on the user's own profile.
  With `LinkUnverified` in use, a present `email_address` no longer means verified.
- **`UserFlags.new_currency_v2_purchase_amount` (field 19) and `new_currency_v2_fee_amount` (field
  20)** (code-payments/flipcash2-protobuf-api#166): the USDF amounts, in quarks, to purchase and to pay as a fee
  when launching a currency through the v2 flow.
- **`kyc.coinbase.v1.Kyc`** (code-payments/flipcash2-protobuf-api#168), a new service that verifies a user's
  identity with Coinbase for a product. `PRODUCT_OFFRAMP` is the only product so far.
  - `GetKycState`, `StartKyc` and `SubmitKyc`, each returning a `KycState`. Its `status` moves
    through `NOT_STARTED`, `ACTION_REQUIRED`, `IN_REVIEW`, `VERIFIED` and `BLOCKED`.
  - The state lists `Requirement`s: an `Individual` field, `TermsOfService` to accept, or a
    `TaxForm` (`TAX_FORM_US_W9`) to attest to.
  - `SubmitKyc` takes an `Individual` (legal name, date of birth, address, SSN, email, phone number,
    purpose of account and source of funds), `TermsOfServiceAcceptance`s and `TaxAttestation`s.
  - Its `Result` adds `INVALID_SUBMISSION`, `NOT_STARTED` and `BLOCKED` to `OK` and `DENIED`.
  - There is no push for state changes; the client polls `GetKycState` while the status is
    `IN_REVIEW`. Coinbase verifies US residents only.

### Changed

- Swift: `Flipcash_Profile_V1_GetProfileResponse` now keeps its fields in heap storage and is
  `@unchecked Sendable`. swift-protobuf made the switch because `UserProfile` grew. Its API is the
  same.

### Unchanged

Nothing was renumbered, and nothing existing changed type or meaning. No service, RPC, message or
enum case was removed.

## 0.26.0

No contract change: the messages and services are the same as 0.25.0. This release adds a second
artifact and moves the existing one's toolchain.

### Added

- `com.flipcash:flipcash2-client-protocol-wire`, the same messages as Wire 7.1.2 classes for
  Kotlin Multiplatform (jvm, android, js for Node, iosArm64, iosSimulatorArm64), in
  `com.codeinc.flipcash.wire.*`. It has messages and protovalidate validators only, no gRPC stubs. Its
  `ByteCompatibilityTest` checks that Wire and protobuf-java encode a message with every field set
  to the same bytes, and decode each other's output.

### Changed

- `com.flipcash:flipcash2-client-protocol` now `api`s `dev.bmcreations:protovalidate-runtime` 0.2.0
  (was 0.1.2) and is built with Kotlin 2.3.21 (was 2.2.20). A consumer that pins an older
  protovalidate-runtime resolves to 0.2.0 on upgrade.

### Unchanged

Nothing was renumbered. No service, RPC, field or enum case was added, removed or changed type.

## 0.25.0

Synced to [`flipcash2-protobuf-api@53316c0e`](https://github.com/code-payments/flipcash2-protobuf-api/commit/53316c0ea38df0af5c28e9a164b093c1724eb270),
picking up [#165](https://github.com/code-payments/flipcash2-protobuf-api/pull/165).
`activity.v1`, `intent.v1` and `messaging.v1` moved.

This release lets the receiver of a DM's opening payment send it back. Nothing existing changed
on the wire. The source breaks are three new oneof cases, each appended after the existing ones.

### Breaking

- `activity.v1.DirectlySentCryptoNotificationMetadata` and `ReceivedCryptoNotificationMetadata`
  each gain `returned_payment` (field 5) in their oneof, and `intent.v1.ChatMetadata`'s oneof
  gains `return_payment` (field 7). An exhaustive `switch` over the Swift oneof, or a `when` over
  Kotlin's `*Case` without an `else`, needs a case for each before it compiles. Code that reads
  these oneofs through `has*()` checks compiles unchanged and drops the new case silently.

### Added

- `messaging.v1.Messaging.GetCashMessageReturnStatus`, with its request and response.
  `Result` is `OK`, `DENIED`, `NOT_FOUND` (0–2) and `Status` is `UNKNOWN`, `AVAILABLE`,
  `RETURNED` (0–2). `RETURNED` never changes again, so a client can stop polling once it sees
  it. `payment_intent_id` is set only on `OK`, and only for the message's `single_receiver`.
- `messaging.v1.CashContent.payment_return` (field 7), of type `CashContent.Return` with
  independent `offer` and `return_of`. `Return.Offer` is empty: its presence is the offer.
  Today only the cash message that opened a DM carries one. A message with `return_of` set
  returns the payment of the message it names, so a client that sees it can stop offering a
  return on that message.
- `intent.v1.ChatMetadata.ReturnPayment` (`message_id`). The return is a `SendPublicPayment`
  from the original message's `single_receiver` back to its sender, in the same DM, for the
  same currency, mint and native amount. **Its intent ID must be the server-issued
  `payment_intent_id`** from `GetCashMessageReturnStatus`, not one the client generates. The
  server refuses any other ID, which is what keeps a payment returnable once across retries
  and devices. Treat that ID as private until the payment is made: anyone who uses it first
  blocks the return.
- `activity.v1.ReturnedPayment` (`chat_id`, `message_id`), naming the DM and the cash message
  whose payment was returned. The server doesn't update it afterwards, so the message may since
  have been deleted.

### Unchanged

Nothing was renumbered. No service, RPC, field or enum case was removed or changed type.

## 0.24.0

Synced to [`flipcash2-protobuf-api@0e167fa6`](https://github.com/code-payments/flipcash2-protobuf-api/commit/0e167fa6c01edcfb5e617974fb6d2b30f9f55b98),
picking up [#164](https://github.com/code-payments/flipcash2-protobuf-api/pull/164). Only
`chat.v1` moved.

This release adds pinned messages to chats. Nothing existing changed on the wire. The one
source break is a new oneof case, appended like every other addition here.

### Breaking

- `chat.v1.MetadataUpdate`'s `kind` oneof gains `pins_changed` (field 9). An exhaustive `switch`
  over the Swift oneof, or a `when` over Kotlin's `KindCase` without an `else`, needs a case for
  it before it compiles. A `when` with an `else` compiles but routes pin events into that
  branch, so check what it does.

### Added

- `chat.v1.Chat.PinMessage`, `UnpinMessage` and `GetPinnedMessages`, with their request and
  response messages. `PinMessageResponse.Result` is `OK`, `DENIED`, `NOT_FOUND`,
  `MESSAGE_NOT_FOUND`, `TOO_MANY_PINS`, `MESSAGE_NOT_ALLOWED` (0–5); the other two results are
  `OK`, `DENIED`, `NOT_FOUND` (0–2). Pin and unpin are no-ops returning `OK` when nothing would
  change, and both return the chat's `PinSummary` on `OK`. The server caps a chat's pins (5
  today) and may raise the cap, so clients must not hardcode it.
- `chat.v1.Pin` (`message_id`, `pinned_by`, `pinned_at`, `message`) and `chat.v1.PinSummary`
  (`latest`, `count`, `version`). `version` moves by one on every real pin or unpin and is
  compared like `RosterSummary.version`: keep the greater.
- `chat.v1.Metadata.pin_summary` (field 19). It may be unset on feed RPCs such as
  `GetDmChatFeed` and `GetGroupChatFeed`, and an unset value there must not clear a summary the
  client already holds.
- `chat.v1.MetadataUpdate.PinsChanged`, with `pinned` or `unpinned` and the summary after the
  change.
- `chat.v1.ViewerState.Permissions.can_pin` (field 4). Today it is true for either member of a
  DM and for a group's creator while they are a member.

### Unchanged

Nothing was renumbered. No service, RPC, field or enum case was removed or changed type.

## 0.23.0

Synced to [`flipcash2-protobuf-api@6de4f9ad`](https://github.com/code-payments/flipcash2-protobuf-api/commit/6de4f9adfd110a55b56fbfc99a5a466b3da789d1),
picking up [#160](https://github.com/code-payments/flipcash2-protobuf-api/pull/160),
[#161](https://github.com/code-payments/flipcash2-protobuf-api/pull/161),
[#162](https://github.com/code-payments/flipcash2-protobuf-api/pull/162) and
[#163](https://github.com/code-payments/flipcash2-protobuf-api/pull/163). `activity.v1`,
`chat.v1`, `event.v1`, `paymentrequest.v1` and `push.v1` moved.

This release makes a public group's minimum balances editable, announces payment request changes
on the chat event stream, links feed payments to the payment request they paid, and adds a test
push. Upgrading breaks source in Swift only, not the wire. One enum gained cases, appended at the
end, so no existing value moved.

### Breaking

- `activity.v1.DirectlySentCryptoNotificationMetadata.boosted_reaction` and
  `ReceivedCryptoNotificationMetadata.boosted_reaction` (field 3 in both) moved into a new
  `oneof context`, next to `requested_payment`. Swift loses `hasBoostedReaction` and
  `clearBoostedReaction` on both; switch on `context` instead. Kotlin keeps `hasBoostedReaction()`
  and gains `getContextCase()`.
- `chat.v1.MetadataUpdate`'s `kind` oneof gains `rules_changed` (field 8). An exhaustive `switch`
  over the Swift oneof, or a `when` over Kotlin's `KindCase` without an `else`, needs a case for
  it before it compiles.

### Added

- `activity.v1.RequestedPayment`, with `chat_id` and `payment_request_id`, set as
  `requested_payment` (oneof field 4) on both notification metadata messages above when the
  payment paid a share of a payment request. It records what the payment was for and is not kept
  up to date: the request may have closed, and fetching it may be denied.
- `chat.v1.EditChatRequest.rules` (field 6), the group's rules in full. Only a public group created
  with a listener minimum balance can be edited, and only its listener and speaker
  `MinimumBalanceRequirement` amounts may change; the proto docs list the limits.
- `EditChatResponse.Result` cases `INVALID_RULES = 7` and `RULES_NOT_SATISFIED = 8`, both
  appended.
- `chat.v1.MetadataUpdate.RulesChanged`, carrying `new_rules` in full, sent on every rules edit.
- `event.v1.ChatUpdate.payment_request_updates` (field 10), a
  `paymentrequest.v1.PaymentRequestUpdateBatch`. Like reaction updates, it is best effort and not
  part of the gap-detected event log.
- `paymentrequest.v1.PaymentRequestUpdate`: a request whole when it is created (`created`), then
  each change as `Updates` at the version it produced, made of `SharePaymentUpdate` and
  `StatusUpdate`. The proto docs give the apply rules: ignore a version already held, apply the
  next one, and refetch on a gap or on an update the client cannot apply. Expiry is never
  announced.
- `push.v1.Push.SendTestPush`, with `SendTestPushRequest` and `SendTestPushResponse`. It sends a
  fixed notification to every device the caller registered a token for.

### Changed

- A public group's `Metadata.rules` can now change after creation. A member who no longer
  satisfies the new listener rules stays a member but cannot speak until they do.
- Payment request changes are announced in real time. Until now the docs told clients to refetch
  a request to see payments and closes land; refetching is now only for reconciling a missed
  update.

### Unchanged

Nothing was renumbered. No service, RPC, field or enum case was removed. Apart from the oneof
move above, no field changed type or number.

## 0.22.0

Synced to [`flipcash2-protobuf-api@b655df17`](https://github.com/code-payments/flipcash2-protobuf-api/commit/b655df1770f1d588736ee3dcb712d9be5ca2cf41),
picking up [#157](https://github.com/code-payments/flipcash2-protobuf-api/pull/157),
[#158](https://github.com/code-payments/flipcash2-protobuf-api/pull/158) and
[#159](https://github.com/code-payments/flipcash2-protobuf-api/pull/159). `chat.v1`,
`messaging.v1` and `common.v1` moved.

This release adds invite links for private groups, plus anonymous reads of an invite and the
chat's roster. Upgrading breaks source in Swift only, not the wire. One enum gained cases,
appended at the end, so no existing value moved.

### Breaking

- `chat.v1.GetKeyEnvelopeResponse.key_envelope` (field 2) moved into a new `oneof envelope`, next
  to `invite_key_bundle`. Swift loses `hasKeyEnvelope` and `clearKeyEnvelope`; switch on
  `envelope` instead. Kotlin keeps `hasKeyEnvelope()` and gains `getEnvelopeCase()`. In either
  language, a client that reads only `key_envelope` sees an empty envelope for a member who joined
  with an invite.
- `common.v1.Username` now accepts 2 to 30 characters, up from 15. Nothing fails to compile, but a
  client that validates, matches or encodes usernames at 15 will reject or truncate names the
  server now issues.

### Added

- Invite RPCs on `chat.v1.Chat`: `CreateInvite`, `GetInvite`, `GetChatInvites` and
  `RevokeInvite`, with `Invite`, `Invite.Status`, `InviteId`, `InviteToken`, `InviteKeyEnvelope`
  and `InviteSecretEnvelope`. Only a private group's creator may create, list or revoke invites
  today. `GetInvite` takes optional `auth`, so a link can be previewed without an account.
- The `Invite` docs specify the client-side crypto: how the token, wrap key and invite ID derive
  from the link's secret (HKDF-SHA256 and SHA-256), the XChaCha20-Poly1305 encryption of the
  chat key, and the creator's Ed25519 signature over it. iOS and Android must compute these
  identically.
- `JoinChatRequest.invite` (field 2), an `InviteParameters` with the invite token and the joiner's
  `InviteSecretEnvelope`. A private group can now be joined with an invite.
- `JoinChatResponse.Result` cases `INVITE_NOT_FOUND = 5`, `INVITE_EXHAUSTED = 6`,
  `INVITE_EXPIRED = 7` and `INVITE_REVOKED = 8`, all appended. An exhaustive `switch` or `when`
  over the result needs them before it compiles.
- `GetKeyEnvelopeResponse.invite_key_bundle` (oneof field 5), returned instead of `key_envelope`
  to a member who joined with an invite and has not yet stored their own envelope with
  `SetKeyEnvelope`.
- `GetKeyEnvelopeResponse.wrapped_by_public_key` (field 4).
- `GetRosterRequest.invite_token` (field 3). A link holder can read the roster with it.
- `chat.v1.ViewerState.Permissions.can_invite` (field 3).
- `messaging.v1.SystemContent` member-joined oneof gains `invited` (field 4), an `Invited` naming
  `invited_by`. A client that renders join messages needs a case for it.

### Changed

- `GetRosterRequest.auth` is no longer required when `invite_token` is set. A request with
  neither is still `DENIED`.
- `GetChat` on a private group without auth now returns its `Metadata` record instead of
  `DENIED`. Its messaging state stays private.
- `JoinChat` on a private group by anyone but the creator is no longer always `DENIED`: it
  succeeds with an `ACTIVE` invite. An invite join also removes the user from the lobby and is
  announced as `RosterUpdate.MemberJoined`, like an admission.

### Unchanged

Nothing was renumbered. No service, RPC, field or enum case was removed. Apart from the oneof
move above, no field changed type or number.

## 0.21.0

Synced to [`flipcash2-protobuf-api@b77bf78f`](https://github.com/code-payments/flipcash2-protobuf-api/commit/b77bf78ff8d9ea1bcbf9aa3afa6696ba7edd37a9),
picking up [#151](https://github.com/code-payments/flipcash2-protobuf-api/pull/151),
[#152](https://github.com/code-payments/flipcash2-protobuf-api/pull/152) (docs only),
[#154](https://github.com/code-payments/flipcash2-protobuf-api/pull/154) (docs only),
[#155](https://github.com/code-payments/flipcash2-protobuf-api/pull/155) and
[#156](https://github.com/code-payments/flipcash2-protobuf-api/pull/156). `paymentrequest.v1` is
new. `activity.v1`, `chat.v1`, `intent.v1` and `messaging.v1` moved.

This release adds payment requests (group splits), payments to several group members at once, and
moderation RPCs for group creators. Upgrading breaks source, not the wire. `CashContent` renamed
two fields and moved one into a oneof, so code reading `amount` or `receiver` stops compiling. Two
enums gained a case, appended at the end, so no existing value moved.

### Breaking

- `messaging.v1.CashContent.amount` (field 2) is now `total_amount`. Same type and number. For a
  payment to several people it is the whole payment.
- `messaging.v1.CashContent.receiver` (field 3) is now `single_receiver`, inside a new
  `oneof recipient`. Kotlin's `getReceiver()`/`hasReceiver()` become `getSingleReceiver()`/
  `hasSingleReceiver()`; Swift's `receiver` becomes `singleReceiver`. An older DM message that
  predates per-message receivers still has neither member of the oneof set.

The binary encoding of both fields is unchanged, so messages written before and after the rename
decode the same way.

### Added

- `paymentrequest.v1.PaymentRequest`, a new service with five RPCs: `CreatePaymentRequest`,
  `GetPaymentRequest`, `GetChatPaymentRequests`, `ClosePaymentRequest` and `MarkPaid`. The one kind
  today is a split in a group chat (`GroupChatPaymentRequest` with a `Split` of per-member
  `Share`s). DMs are not supported. No event announces a change to a request; clients refetch it.
  - In a private group the split's title and description are `EncryptedPaymentRequestText` under
    the chat key. Everything else, including shares and payments, is visible to the server.
  - `GetPaymentRequestResponse.payment_intent_id` is the intent ID a debtor's payment of their share
    must use. The server issues one per share, so a share is paid at most once.
- `messaging.v1.PaymentRequestWidget`, sent as `WidgetContent.payment_request` (oneof field 3). It
  carries only the request's ID.
- `intent.v1.ChatMetadata.requested_payment` (oneof field 6), a `RequestedPayment` naming the
  `payment_request_id` whose share a `SendPublicPayment` pays.
- `messaging.v1.CashContent.multi_receiver` (oneof field 5), a `Payments` list of 2 to 10
  `Payment { receiver, native_amount, quarks }`. A group payment to several members is an ocp
  `SendPublicMultiPayment`.
- `messaging.v1.CashContent.payment_request_id` (field 6), set only on the cash message posted when
  a debtor pays their share.
- Chat moderation RPCs on `chat.v1.Chat`: `SilenceUser`, `UnsilenceUser`, `BanUser`, `UnbanUser` and
  `GetRestrictedUsers`, with `SilenceState`, `BanState` and `RestrictedUser`. The chat's creator
  cannot be silenced or banned.
- `chat.v1.ViewerState.restrictions` (field 3), carrying the viewer's `silence`. A timed silence
  lapses with no event, so the client owns the countdown.
- `chat.v1.ViewerState.Permissions.moderation` (field 2), a `ModerationPermissions` with
  `can_silence` and `can_ban`.
- `JoinChatResponse.Result.BANNED = 4` and `EnterLobbyResponse.Result.BANNED = 6`, both appended.
  An exhaustive `switch` or `when` over either needs the new case before it compiles.

### Changed

- Reaction boosts are now allowed in DMs. A DM boost pays the other member the whole amount as one
  `SendPublicPayment`. No field changed; the `activity.v1.BoostedReaction` and
  `intent.v1.ChatMetadata.ReactionBoost` docs now cover DMs.
- `SendMessage` and `EditMessage` document that `ENCRYPTION_REQUIRED` also applies to DMs.

### Unchanged

Nothing was renumbered. No service, RPC or enum case was removed. Apart from the `CashContent`
rename above, no field was removed or changed type.

## 0.20.0

Synced to [`flipcash2-protobuf-api@733ea7f9`](https://github.com/code-payments/flipcash2-protobuf-api/commit/733ea7f9f33291b9631f0176fab5485acf161fab),
picking up [#147](https://github.com/code-payments/flipcash2-protobuf-api/pull/147),
[#148](https://github.com/code-payments/flipcash2-protobuf-api/pull/148) and
[#149](https://github.com/code-payments/flipcash2-protobuf-api/pull/149) (docs only). `community.v1`
is new. `activity.v1`, `chat.v1`, `intent.v1` and `messaging.v1` moved.

This release adds the Community service, paid reaction boosts and a holdings summary on gated group
chats. Everything is additive. Two enums gained a case, appended at the end, so no existing value
moved. An exhaustive `switch` or `when` over either enum needs the new case before it compiles.

### Added

- `community.v1.Community`, a new service with one RPC, `GetCommunity`. It looks a community up by
  `mint` and returns `CommunityMetadata` (`mint`, `name`, `leader`, and up to 25
  `top_holder_chats`), or `NOT_FOUND`.
- Reaction boosts. A payer puts money behind a reaction they already hold on a group message:
  - `intent.v1.ChatMetadata.reaction_boost` (oneof field 5), a `ReactionBoost` naming the
    `message_id` and `emoji`.
  - A boost that pays two people, the sender and the group's creator split 80/20, is an ocp
    `SendPublicMultiPayment`, so it needs `ocp-client-protocol` 0.8.0 or later. A boost that pays
    one person is a `SendPublicPayment`.
  - `messaging.v1.Reactor.boost_usd` (field 4), `EmojiReaction.boost_usd` (field 6),
    `ReactionUpdate.boost_usd` (field 8) and `ReactionUpdate.actor_boost_usd` (field 9).
  - `ReactionUpdate.Action.BOOSTED = 3`.
  - `RemoveReactionResponse.Result.CANNOT_REMOVE_BOOSTED = 3`. A boosted reaction is permanent.
  - `activity.v1.BoostedReaction`, set as `boosted_reaction` (field 3) on both
    `DirectlySentCryptoNotificationMetadata` and `ReceivedCryptoNotificationMetadata` when the
    payment was a boost.
- `chat.v1.Metadata.holdings_summary` (field 18), a `HoldingsSummary` of the group members' holdings
  of the currency the group is gated on (`mint`, `quarks`, `holder_count`, `as_of`). It is set only
  for public groups gated on a single Flipcash-launched currency with enough holders. It is a
  periodic snapshot, and no event announces a change.

### Changed

- Reactor lists, `sample_reactors` and `ReactionSummary.reactions` now sort boosted entries first,
  by `boost_usd` descending, then fall back to the previous order. Nothing changed on the wire, but
  a client that re-sorts by `version` alone will disagree with the server.
- `GetReactors` now documents that a paging token the server no longer recognises, such as one
  issued under the old order, is answered with the first page rather than an error. Don't keep
  tokens across sessions.

### Unchanged

Nothing was renumbered. No service, RPC, message, field or enum case was removed or changed type.

## 0.19.0

Synced to [`flipcash2-protobuf-api@1897108a`](https://github.com/code-payments/flipcash2-protobuf-api/commit/1897108ae75e032fc5f7de13cf6e9cadcec9deda),
picking up [#139](https://github.com/code-payments/flipcash2-protobuf-api/pull/139) (docs only),
[#140](https://github.com/code-payments/flipcash2-protobuf-api/pull/140),
[#141](https://github.com/code-payments/flipcash2-protobuf-api/pull/141),
[#142](https://github.com/code-payments/flipcash2-protobuf-api/pull/142),
[#143](https://github.com/code-payments/flipcash2-protobuf-api/pull/143),
[#144](https://github.com/code-payments/flipcash2-protobuf-api/pull/144),
[#145](https://github.com/code-payments/flipcash2-protobuf-api/pull/145) and
[#146](https://github.com/code-payments/flipcash2-protobuf-api/pull/146). `poll.v1` is new;
`intent.v1` and `messaging.v1` moved; `chat.v1` changed only in comments.

This release adds polls, payments in group chats, link previews and structured system messages. One
enum moved, which is wire-compatible but breaks source in both languages.

### Moved

- `ChatMetadata.DmPayment.Action` is now the top-level enum `PaymentAction`, shared by DM and
  group payments. Its cases keep their values (`DEFAULT = 0`, `SEND = 1`, `TIP = 2`) and
  `DmPayment.action` keeps field 2, so the wire format is unchanged. Code naming the old type has
  to be updated: `Flipcash_Intent_V1_ChatMetadata.DmPayment.Action` becomes
  `Flipcash_Intent_V1_PaymentAction` in Swift, and `ChatMetadata.DmPayment.Action` becomes
  `PaymentAction` in Kotlin.

### Added

- A `Poll` service in `poll.v1` with `CreatePoll`, `GetPoll`, `GetPolls` and `Vote`, and its model:
  count or balance-weighted polls of 2 to 10 options, single or multiple choice, a required end
  time 5 minutes to 30 days out, and question text that is plaintext in a group that is not
  private and encrypted in a private one. Results come back as count, balance, ranked or withheld,
  and every vote result model carries `total_voters`.
- `WidgetContent.poll` (field 2), a `PollWidget` carrying only the poll's ID. In a group that is not
  private, `SendMessage` accepts it only from the poll's creator, in the poll's own chat, while the
  poll is `OPEN`. A private group sends it inside `EncryptedContent`, where clients do those checks
  and render a mismatch as unsupported.
- `ChatMetadata.group_payment` (field 4), a `GroupPayment` for paying another member of a group
  chat. The payment's destination owner names the recipient, who must be a member. Only `DEFAULT`
  and `SEND` are accepted; the server denies `TIP`.
- `CashContent.receiver` (field 3, previously reserved), the user who received the cash. It is
  always set in a group chat. In a DM it is set on new messages only, so a client reading older DM
  messages still has to treat the other member as the receiver when it is unset.
- `TextContent.link_previews` (field 2), at most one `LinkPreview` with a `url`, `title`, optional
  `description` and optional `image`. The sending device builds the preview, so its title,
  description and image are the sender's claim; the comments on `LinkPreview` spell out the
  validation rules and how clients have to render the host.
- `SystemContent.type`, a required oneof whose first case is `user_joined` (field 2). `UserJoined`
  names the user and how they joined: `direct`, or `admitted` with the user who let them in.
  `fallback_text` is unchanged and still always set; a client renders it only for a variant it
  does not recognize.

### Changed

- `EncryptedContent.ciphertext` may now be up to 28672 bytes, up from 17408, to fit a maximum-length
  text with a link preview.

### Unchanged

Nothing was renumbered. Every result enum in this release is new, so no existing case moved. Apart
from the `PaymentAction` move, no existing field changed type or meaning, and no service, RPC,
message or enum case was removed.

## 0.18.0

Synced to [`flipcash2-protobuf-api@9d44350b`](https://github.com/code-payments/flipcash2-protobuf-api/commit/9d44350b8d4d8eda9d63cff405238bd0e2920409),
picking up [#135](https://github.com/code-payments/flipcash2-protobuf-api/pull/135),
[#136](https://github.com/code-payments/flipcash2-protobuf-api/pull/136),
[#137](https://github.com/code-payments/flipcash2-protobuf-api/pull/137) and
[#138](https://github.com/code-payments/flipcash2-protobuf-api/pull/138). Only `chat.v1` moved;
`blob.v1` changed only in comments.

### Renumbered

- `EditChatResponse.Result`: `COVER_PICTURE_BLOB_NOT_ACCEPTED` is inserted at 5, and
  `DESCRIPTION_MODERATED` moves from 5 to 6. 0.17.0 shipped `DESCRIPTION_MODERATED = 5`, so a
  0.17.0 client reads a cover-picture rejection from a current server as a moderated description,
  and does not recognize 6 at all. Code that maps this enum by raw value, such as iOS's
  `Error*(rawValue:)`, has to be re-checked case by case, not only extended.

No other field or enum moved. `StartChatResponse.Result` gains its new case at the end.

### Renamed

The group picture becomes the profile picture, to tell it apart from the new cover picture. Field
numbers are unchanged, so this is wire-compatible but breaks source in both languages.

- `Metadata.picture` → `profile_picture` (= 9).
- `picture` → `profile_picture` (= 2) on `PublicGroupChatParameters` and
  `PrivateGroupChatParameters`.
- `EditChatRequest.picture` → `profile_picture` (= 3), and its type `Picture` → `ProfilePicture`.
- `MetadataUpdate.picture_changed` → `profile_picture_changed` (= 5), and `PictureChanged` →
  `ProfilePictureChanged` with `new_picture` → `new_profile_picture`.
- `PICTURE_BLOB_NOT_ACCEPTED` → `PROFILE_PICTURE_BLOB_NOT_ACCEPTED` on `StartChatResponse.Result`
  (= 3) and `EditChatResponse.Result` (= 4).

### Added

- Group cover pictures, the banner behind a chat's profile view.
  - `Metadata.cover_picture` (= 17). The feed RPCs may leave it unset even when one is set, so a
    feed result must not clear a cover picture the client already holds; `GetChat` returns it.
  - Set at creation through `cover_picture` on `PublicGroupChatParameters` (= 5) and
    `PrivateGroupChatParameters` (= 4), and changed through `EditChatRequest.cover_picture`
    (= 5, a `CoverPicture { blob_id }` wrapper).
  - Announced as `MetadataUpdate.CoverPictureChanged` (= 7, `new_cover_picture`).
  - `COVER_PICTURE_BLOB_NOT_ACCEPTED` on `StartChatResponse.Result` (= 7) and
    `EditChatResponse.Result` (= 5, see above).
- `RosterUpdate.MembershipChanged` (= 3), an empty case for a roster change the recipient is not
  shown. Apply its `roster_summary` by version and leave the cached member list alone.
- `Chat.SampleChatters`, a public sample of up to 100 members of a public group: its creator, then
  the most recent senders. Auth is optional. Returns `SampledChatter` (`user_profile`,
  `last_sent_at`, `is_creator`) and `has_more`.
- `Chat.SetFeaturedGroups` and `Chat.GetFeaturedGroups`, an ordered list of up to 10 public groups a
  user shows on their profile. `GetFeaturedGroups` looks the user up by `username`, takes optional
  auth, and returns each group as a list view shows it, without `cover_picture` or any viewer or
  messaging state.

### Changed behavior

- `GetRoster` now requires membership. A non-member whom a group's listener rules let read its
  messages used to get the roster and now gets `DENIED`. `SampleChatters` is the public
  alternative.

### Upgrading

Expect compile errors from the renames. Beyond those, an exhaustive `MetadataUpdate` switch needs
`CoverPictureChanged`, an exhaustive `RosterUpdate` switch needs `MembershipChanged`, and anything
that calls `GetRoster` for a group the user has not joined needs to stop.

## 0.17.0

Synced to [`flipcash2-protobuf-api@3bb442d3`](https://github.com/code-payments/flipcash2-protobuf-api/commit/3bb442d359dd8452b4e3eca5f5c1ca463e7f5a4b),
picking up [#134](https://github.com/code-payments/flipcash2-protobuf-api/pull/134). Only `chat.v1`
moved.

### Added

- Group descriptions, up to 160 characters and moderated like the title.
  - `chat.v1.Metadata.description` (= 16).
  - Set at creation through `description` on `PublicGroupChatParameters` (= 4) and
    `PrivateGroupChatParameters` (= 3). Optional; empty sets none.
  - Changed through `EditChatRequest.description` (= 4), a `Description { value }` wrapper: unset
    leaves the description alone, and a set wrapper with an empty `value` clears it.
  - Announced as `MetadataUpdate.DescriptionChanged` (= 6, `new_description`).
- `DESCRIPTION_MODERATED` on `StartChatResponse.Result` (= 6) and `EditChatResponse.Result` (= 5).
  The response's `flagged_category` is set for it, as it is for `TITLE_MODERATED`.

### Upgrading

Nothing existing changed: no renames, and no field or enum renumbering. Both new result cases come
after the existing ones. A client that ignores `description` keeps working, but one with an
exhaustive `MetadataUpdate` switch needs a `DescriptionChanged` case.

## 0.16.0

Synced to [`flipcash2-protobuf-api@ec66e6b1`](https://github.com/code-payments/flipcash2-protobuf-api/commit/ec66e6b12c59d7eae3281341e74fe8853c90a306),
picking up [#132](https://github.com/code-payments/flipcash2-protobuf-api/pull/132) and
[#133](https://github.com/code-payments/flipcash2-protobuf-api/pull/133). `chat.v1`, `event.v1`,
`messaging.v1` and `profile.v1` moved; `blob.v1` changed only in comments.

### Changed

- `StartChatRequest`'s `group` oneof case is now `public_group`, and its message
  `GroupChatParameters` is now `PublicGroupChatParameters`. The field number is still 1, so this is
  wire-compatible, but every call site that sets or reads it stops compiling on upgrade
  (`setGroup`/`group` in Kotlin, `.group` in Swift).

### Added

- Private groups. `StartChatRequest` gains a `private_group` case (= 2) with
  `PrivateGroupChatParameters` (`title`, 1–64 characters; optional `picture`). A private group is
  visible once created, but nothing can happen in it until its creator stores the group's key.
- Seven `Chat` RPCs for the lobby and keys: `EnterLobby`, `LeaveLobby`, `GetLobbyMembers`,
  `AdmitLobbyMember`, `DenyLobbyMember`, `SetKeyEnvelope` and `GetKeyEnvelope`, each with its own
  `Result` enum. A user waits in the lobby until the creator admits or denies them; admitting is
  the only way to hand another user a key envelope, and the admission arrives as an ordinary
  `RosterUpdate.MemberJoined`. A denial is not announced to the denied user.
- `chat.v1.KeyEnvelope` (`scheme`, 24-byte `nonce`, 48-byte `ciphertext`): the group's 32-byte chat
  key, wrapped per member. The first envelope a caller stores for themself stands; a different one
  afterwards returns `ALREADY_SET`. There is no forward secrecy, and a member who leaves still knows
  the chat key.
- `chat.v1.Lobby`, `LobbyMember`, `LobbyUpdate` and `LobbyUpdateBatch`, and
  `event.v1.ChatUpdate.lobby_updates` (= 9) carrying members entering and leaving a lobby.
- `chat.v1.Metadata.is_private` (= 14) and `in_lobby` (= 15). `in_lobby` is per-viewer: there is no
  RPC that lists the lobbies a caller is waiting in, so a client reads it from `GetChat`.
- `messaging.v1.EncryptedContent.Scheme.CHAT_KEY_XCHACHA20POLY1305` (= 2), the scheme private groups
  use. Clients render a scheme they don't recognize as unsupported.
- `ENCRYPTION_REQUIRED` on `SendMessageResponse.Result` (= 3) and `EditMessageResponse.Result`
  (= 6): the chat is a private group and the content is not `EncryptedContent`.
- Profile bios and cover pictures: `UserProfile.bio` (= 12, up to 160 characters) and
  `cover_picture` (= 13), set through the new `Profile.SetBio` and `Profile.SetCoverPicture` RPCs.
  `SetBio` can come back `FAILED_MODERATED` with a `flagged_category`; `SetCoverPicture` reports blob
  state the same way `SetProfilePicture` does.

### Upgrading

The `public_group` rename is the one source break. No field or enum value was renumbered: every new
enum case is appended after the existing ones, so `Error*(rawValue:)` mappings keep their meaning.

## 0.15.0

Synced to [`flipcash2-protobuf-api@993127b5`](https://github.com/code-payments/flipcash2-protobuf-api/commit/993127b50e42046ee2f290f122b05625774a0661),
picking up [#130](https://github.com/code-payments/flipcash2-protobuf-api/pull/130) and
[#131](https://github.com/code-payments/flipcash2-protobuf-api/pull/131). Only `chat.v1` moved.

### Added

- `Chat.GetMentionSuggestions`, a new RPC: a ranked pool of people to suggest after an @ in a group
  chat, most relevant first. Today that's the group's most recent senders, including people who
  have since left. It is not paged and not complete; the server returns up to 200, and the client
  filters the pool locally as the user types. A DM is `DENIED`.
- `GetMentionSuggestionsRequest` (`chat_id`, `auth`) and `GetMentionSuggestionsResponse`
  (`result`: `OK`, `DENIED`, `NOT_FOUND`; repeated `suggestions`).
- `chat.v1.MentionSuggestion`: a `UserProfile` with `user_id` and `username` always set, and
  `last_sent_at`, unset for someone suggested for another reason. It is not a `Member`.

### Upgrading

Nothing existing changed: no renames, and no field or enum renumbering. The server already drops
the caller, users the caller blocked, and users without a username from the pool, so a client
doesn't need its own username filter on these results.

## 0.14.1

Synced to [`flipcash2-protobuf-api@d082b0a3`](https://github.com/code-payments/flipcash2-protobuf-api/commit/d082b0a3dd268f884f75402ccd355b6548612221),
picking up [#129](https://github.com/code-payments/flipcash2-protobuf-api/pull/129). Only `chat.v1`
moved.

### Added

- `chat.v1.CreatorRequirement`, a new empty message and a new `SpeakerRules` rule case
  (`creator = 4`): only the chat's creator, as given by `Metadata.creator`, may speak.

### Upgrading

Nothing existing changed: no renames, and no field or enum renumbering. A client that switches
exhaustively over the `SpeakerRules` rule needs a case for `creator`. Until it has one, a chat with
this rule reaches that client as an unset or unknown rule, so decide what an unrecognized speaker
rule does before the server starts sending it.

## 0.14.0

Synced to [`flipcash2-protobuf-api@df1cb04e`](https://github.com/code-payments/flipcash2-protobuf-api/commit/df1cb04e71fef7ce77a6a537e0a106fde6452a8f),
picking up [#127](https://github.com/code-payments/flipcash2-protobuf-api/pull/127) and
[#128](https://github.com/code-payments/flipcash2-protobuf-api/pull/128). `account.v1` and
`profile.v1` moved; `messaging.v1` changed only in a comment.

One RPC is renamed, which changes its gRPC method path, so this release is not wire-compatible with a
server that still serves the old name. The other renames break source only. No field or enum number
changed.

### Added

- `profile.v1.UserProfile.is_username_auto_assigned` (field 11, `bool`): true when the server
  assigned the current username from the display name, rather than the user choosing it with
  `SetUsername`. Choosing a different username clears it. It is private: set only on the caller's
  own profile, and false for anyone else's and when there is no username.

### Changed

Renamed, with numbers unchanged:

| Before | After | Swift | Kotlin |
|---|---|---|---|
| `profile.v1.TipCardCustomization` | `FlipcardCustomization` | `Flipcash_Profile_V1_TipCardCustomization` → `…FlipcardCustomization` | `TipCardCustomization` → `FlipcardCustomization` |
| `UserProfile.tip_card_customization = 7` | `flipcard_customization = 7` | `tipCardCustomization` → `flipcardCustomization` | `getTipCardCustomization()` → `getFlipcardCustomization()` |
| `account.v1.TipPresets` | `SendPresets` | `Flipcash_Account_V1_TipPresets` → `…SendPresets` | `TipPresets` → `SendPresets` |
| `UserFlags.tip_presets = 15` | `send_presets = 15` | `tipPresets` → `sendPresets` | `getTipPresetsList()` → `getSendPresetsList()` |
| rpc `Profile.UpdateTipCard` | `UpdateFlipcard` | `updateTipCard` → `updateFlipcard` | `updateTipCard` → `updateFlipcard` |
| `UpdateTipCardRequest` / `UpdateTipCardResponse` | `UpdateFlipcardRequest` / `UpdateFlipcardResponse` | same rename | same rename |

`SendPresets.minimum` is now documented as the least a payment that opens a DM may be when the
recipient has set no `min_dm_chat_init_fee`, and the least such a fee may be. `low`, `medium` and
`high` are one-tap amounts. The fields did not change.

### Upgrading

**`UpdateFlipcard` is a wire change.** gRPC calls a method by name, so the path moves from
`/flipcash.profile.v1.Profile/UpdateTipCard` to `/flipcash.profile.v1.Profile/UpdateFlipcard`. A
client on 0.14.0 fails against a server that only serves `UpdateTipCard`, and an older client fails
against a server that only serves `UpdateFlipcard`. The request and response shapes, and the
`Result` enum, are unchanged.

**The other renames are compile errors, not wire changes.** Code that names any of the message or
field symbols above has to be updated before it builds. Proto JSON encodes field names, so anything
serializing `UserProfile` or `UserFlags` as JSON sees `flipcardCustomization` and `sendPresets`.

**`is_username_auto_assigned` is free to ignore.** It defaults to false, so a client that does not
read it behaves as before.

## 0.13.0

Synced to [`flipcash2-protobuf-api@3d6de707`](https://github.com/code-payments/flipcash2-protobuf-api/commit/3d6de707e8b013435b802ea3c37ddf6fff21ba6d),
picking up [#123](https://github.com/code-payments/flipcash2-protobuf-api/pull/123) through
[#126](https://github.com/code-payments/flipcash2-protobuf-api/pull/126). `chat.v1`, `intent.v1`,
`messaging.v1` and `profile.v1` moved.

The binary wire format is unchanged, but tip DMs are now plain DMs, and that rename breaks source in
both languages. Every other change is additive.

### Added

- `messaging.v1.WidgetContent`, a new `Content.type` case (`widget = 8`), for messages that clients
  render as a native widget. Its required `type` oneof has one case, `share_profile = 1`, holding
  the new `ShareProfileWidget` with a required `username` (field 1, `common.v1.Username`). A client
  that does not recognize the widget variant renders the message as unsupported.
- `chat.v1.Never`, a new empty message and a new `SpeakerRules` rule case (`never = 3`): nobody may
  speak.
- `profile.v1.SetDisplayNameResponse.username` (field 3, `common.v1.Username`). The server may now
  auto-assign a username derived from the display name, so this carries the caller's current
  username. It is set only when `result == OK`, and unset if the caller has no username.

### Changed

Renamed, with numbers unchanged:

| Before | After | Swift | Kotlin |
|---|---|---|---|
| `chat.v1.ChatType.TIP_DM = 2` | `DM = 2` | `.tipDm` → `.dm` | `TIP_DM` → `DM` |
| `intent.v1.ChatMetadata.TipDmPayment` | `DmPayment` | `.TipDmPayment` → `.DmPayment` | `TipDmPayment` → `DmPayment` |
| `ChatMetadata.tip_dm_payment = 3` | `dm_payment = 3` | `tipDmPayment` / `.tipDmPayment` → `dmPayment` / `.dmPayment` | `getTipDmPayment()` / `TIP_DM_PAYMENT` → `getDmPayment()` / `DM_PAYMENT` |
| `DmPayment.Location.TIPCARD = 0` | `FLIPCARD = 0` | `.tipcard` → `.flipcard` | `TIPCARD` → `FLIPCARD` |

`DmPayment.Action.DEFAULT` is now documented as meaning `SEND`: the payment shows as sent, not
tipped. The value did not change.

### Upgrading

**The renames are compile errors, not wire changes.** Binary protobuf carries field and enum
numbers, so an old client and a new one still read each other's messages. Code that names any of
the four symbols above has to be updated before it builds. Proto JSON encodes enums by name, so
anything that serializes these enums as JSON sees `DM` and `FLIPCARD` in place of the old names.

**Read `username` back after `SetDisplayName`.** Setting a display name can now change the
caller's username. A client that caches the username should replace it with the response's value
on `OK`.

**`WidgetContent` needs a fallback before the server sends it.** A client that switches
exhaustively over `Content.type` needs a case for `widget`, and an unknown widget variant renders
as unsupported.

### Unchanged

Nothing was renumbered. `Content.widget` and `SpeakerRules.never` are appended to their oneofs, and
`SetDisplayNameResponse.username` takes a free number. No service, RPC or enum case was removed.
Everything else in the diff is comments.

## 0.12.0

Synced to [`flipcash2-protobuf-api@9ebf55fe`](https://github.com/code-payments/flipcash2-protobuf-api/commit/9ebf55fef834c1a47ae995ae22cad28d79080f2c),
picking up [#117](https://github.com/code-payments/flipcash2-protobuf-api/pull/117) through
[#122](https://github.com/code-payments/flipcash2-protobuf-api/pull/122). `blob.v1`, `chat.v1`,
`messaging.v1` and `push.v1` moved.

Most of this release is end-to-end encryption for DMs: an encrypted content type, encrypted blob
uploads for DM media, and a per-chat flag for migrating DMs over. It is additive on the wire, but
one existing Swift accessor is gone and pushes can now arrive without the message, so the upgrade is
not free on iOS. Both are under Upgrading.

### Added

End-to-end encrypted DMs, in `messaging.v1`:

- `EncryptedContent`, a new `Content.type` case (`encrypted = 7`), carrying `scheme` (field 1),
  a 24-byte `nonce` (field 2) and `ciphertext` (field 3, up to 17408 bytes including the 16-byte
  tag). The plaintext is a serialized `Content` holding a `TextContent`, a `MediaContent`, or a
  `ReplyContent` of either. `EncryptedContent.Scheme` has `UNKNOWN = 0` and
  `X25519_XCHACHA20POLY1305 = 1`. The proto comment on `EncryptedContent` specifies the key
  derivation, AAD and blob format in full; follow it rather than this summary.
- `SendMessageResponse.Result.ENCRYPTION_NOT_ALLOWED = 2` and
  `EditMessageResponse.Result.ENCRYPTION_NOT_ALLOWED = 5`, returned when `EncryptedContent` is sent
  to a chat that is not a DM.

Encrypted blobs, in `blob.v1`:

- `InitiateExternalUploadRequest.end_to_end_encrypted_for`, a oneof whose only case is
  `chat = 4` (`common.v1.ChatId`). The caller must be a member of that DM. `mime_type` must be
  `application/octet-stream`, and the server checks only the size.
- `EncryptedBlobMetadata`, a new empty message and a new `BlobMetadata.kind` case
  (`encrypted = 5`), marking a blob uploaded that way.
- `UploadPolicy.encrypted` (field 4) and the new `EncryptedConstraints`, with `max_size_bytes`
  (field 1, the only enforced limit) and advisory `image` bounds (field 2). Unset when the caller
  may not upload encrypted blobs.

Chat metadata, in `chat.v1.Metadata`:

- `creator` (field 13, `common.v1.UserId`), set for group chats only.
- `use_e2ee` (field 100, `bool`), true when clients should send new content in this DM as
  `EncryptedContent`. Always false for group chats. It is transitional and will be deprecated once
  E2EE launches. The Swift accessor is `useE2Ee`.

Push, in `push.v1.ChatMetadata`:

- `message_id` (field 5, `messaging.v1.MessageId`), sent in place of the full message when the
  message would push the payload over the 4KB FCM/APNs limit.

### Changed

- `ChatMetadata.message` (field 3) now sits inside a new `message_ref` oneof alongside
  `message_id`. The field number and type are unchanged, so this is wire-compatible. In Swift the
  generated `hasMessage` and `clearMessage()` are gone; read `messageRef` instead. Kotlin keeps
  `hasMessage()` and gains `getMessageRefCase()`.
- `ChatMetadata.sending_user_id` is no longer deprecated. It is set whether the push carries the
  message or only its ID.
- `Chat.GetChat` documents an unauthenticated read: with `auth` unset, the caller gets the chat's
  public view, and `view_mode` must be `REDACTED`. Any other mode, or a DM, is `DENIED`. No field
  changed.

### Upgrading

**A chat push may no longer carry the message.** This applies to every client, including one that
never upgrades: the server now omits the message from a push for a long message and sends
`message_id` instead, which an older client sees as `message` simply unset. The push's title and
body are still set, so the notification can be shown either way. A client that needs the message,
to decrypt it or to store it for a muted chat, fetches it with `Messaging.GetMessage` using
`message_id` and the chat ID from `Payload.navigation`.

**`EncryptedContent` needs handling before a DM turns on `use_e2ee`.** The server cannot read,
moderate or preview it. A client that cannot decrypt a message, or decrypts a type outside the
allowed three, renders it as unsupported rather than failing.

### Unchanged

Nothing was renumbered. Both new `Result` cases are appended after the last existing case (`DENIED`
and `CONFLICT` respectively), so no positional `rawValue` mapping shifts. `Content.encrypted` and
`BlobMetadata.encrypted` are appended to their oneofs, and every new field takes a free number. No
service, RPC, message or enum case was removed. Everything else in the diff is comments.

## 0.11.0

Synced to [`flipcash2-protobuf-api@4ccbbe43`](https://github.com/code-payments/flipcash2-protobuf-api/commit/4ccbbe43197ec6cc2d7a3f0681a73f799cdcfb46),
picking up [#114](https://github.com/code-payments/flipcash2-protobuf-api/pull/114) through
[#116](https://github.com/code-payments/flipcash2-protobuf-api/pull/116). Only `chat.v1` moved.

Additive throughout: a chat's roster becomes readable page by page, a group chat becomes editable,
and the server starts telling each viewer what it will let them do. Nothing existing changed number,
type or meaning, so the upgrade itself is free. Two of the additions carry client obligations that
are not visible in the generated code; those are under Upgrading.

### Added

Roster paging, on `chat.v1.Chat`:

- `GetRoster(GetRosterRequest) returns (GetRosterResponse)` pages a chat's roster, most recently
  joined first. Page size comes from `common.v1.QueryOptions` and is capped at 100; ordering is
  fixed and not client-selectable. The `common.v1.PagingToken` is opaque, server-generated and bound
  to `chat_id` — it is refused with another chat. `GetRosterResponse.Result` is `OK`, `DENIED`,
  `NOT_FOUND`. A member may read the roster, as may a non-member the group's listener rules admit; a
  viewer who may only preview the chat is `DENIED`.
- Every page carries the chat's `RosterSummary`, so `member_count` and `version` arrive with the
  members rather than needing a separate read.
- Pointers are hydrated for a DM's participants only. A group's members carry none, because group
  pointer advances are never broadcast and a page of them would be stale as soon as it was served.
- `Member.joined_at` (field 4) and `Member.version` (field 5). `joined_at` is when the member most
  recently joined, so a member who left and rejoined carries the rejoin time. `version` is the
  roster version that placed them — equal to `roster_summary.version` on the
  `RosterUpdate.MemberJoined` that announced it, and zero for a member present at the chat's
  creation and for every DM participant. Both are set on a `GetRoster` page and on `MemberJoined`,
  and unset on `Metadata.members`, which carries only the viewer's own entry.

Group chat editing, on `chat.v1.Chat`:

- `EditChat(EditChatRequest) returns (EditChatResponse)` changes a group chat's `title`, `picture`,
  or both. Every field is optional and only the ones set are changed. The edit is atomic, so a
  refusal of any part applies none of it, and a request that sets nothing returns `OK`.
- `EditChatResponse.Result` is `OK`, `DENIED`, `NOT_FOUND`, `TITLE_MODERATED`,
  `PICTURE_BLOB_NOT_ACCEPTED`. `TITLE_MODERATED` carries the tripped `moderation.v1.FlaggedCategory`
  in `flagged_category`; every other result leaves it `NONE`. `OK` carries the post-edit `Metadata`
  in `chat`, including the renditions the server derived.
- A new picture is a blob the caller has already uploaded through BlobStorage: the client uploads
  only the ORIGINAL and passes its `BlobId` once the blob is `READY`.
- `MetadataUpdate.TitleChanged` (oneof case 4) and `MetadataUpdate.PictureChanged` (oneof case 5),
  one per field actually changed, delivered to the chat's members including the editor's other
  devices.

Per-viewer permissions:

- `ViewerState.permissions` (field 2) and the nested `ViewerState.Permissions`, whose only flag so
  far is `can_edit` — whether the viewer may call `EditChat` on this chat. Each flag is named for
  the RPC it gates and defaults to false, so an unset flag always means the action is not permitted.
- `ViewerState` is now documented as always present for a member. It remains absent when the chat
  holds nothing about the viewer.

### Upgrading

Nothing forces a change. Both obligations below arrive only with the features that carry them.

**A `GetRoster` page is not authoritative on its own.** A DM's roster and a small group's are read
whole, at exactly `roster_summary.version`. A large group's is paged from an index that trails
membership writes, so a page may lag its own summary: a member who just joined may be absent, one
who just left may be present. The client cannot see which case it is in, so it must follow the
weaker contract — merge each page against what the event stream has already delivered, per member,
by `Member.version`, the greater winning. A member absent from a fully read roster is gone unless
the client holds their join above that page's `roster_summary.version`, and a join that lands during
the walk arrives only as a `RosterUpdate`.

**`can_edit` is not derivable.** It is computed from the viewer's standing in the chat and the
chat's rules, neither of which the client holds in full. Show the edit affordance if and only if the
flag is set, rather than inferring it from membership or chat kind, and expect it to move: a change
advances `ViewerState.version` and arrives as `MetadataUpdate.ViewerStateChanged`.

### Unchanged

Nothing was renumbered, and nothing existing changed type or meaning. `Member.joined_at` and
`Member.version` are appended after `pointers` (field 3); the two `MetadataUpdate` cases are
appended after `viewer_state_changed` (case 3); `ViewerState.permissions` takes the free field 2
between `settings` (1) and `version` (10), which does not move. Both new `Result` enums belong to
new messages, so no positional `rawValue` mapping over an existing enum shifts. No service, RPC,
message or enum case was removed. Everything else in the diff is comments.

## 0.10.0

Synced to [`flipcash2-protobuf-api@dd5e92db`](https://github.com/code-payments/flipcash2-protobuf-api/commit/dd5e92db6f76700ab6b565f4eff1f9fb25140c9a),
picking up [#103](https://github.com/code-payments/flipcash2-protobuf-api/pull/103) through
[#113](https://github.com/code-payments/flipcash2-protobuf-api/pull/113) — eleven upstream commits,
the largest sync so far.

One field changes type in place, so this upgrade is not free. Everything else is additive: chat
muting, a Reporting service, and a redaction model that lets a non-member preview a group without
being shown what it says.

### Breaking

`messaging.v1.EmojiReaction.reacted_by_self` (`bool`, field 3) is replaced by `self_reactor`
(`Reactor`, field 3). Same field number, different wire type — varint to length-delimited — so this
is not a field that can be read either way. A 0.9.0 client parsing a 0.10.0 response does not see a
missing field, it sees a malformed one.

The replacement carries more than the bit it replaces. `self_reactor` is set exactly when the viewer
currently reacts with that emoji, and it is the same `Reactor` entry the reactor list carries, so a
client can place itself in a partially loaded reactor list by its `version` instead of paging
`GetReactors` to find its own row. Its presence answers "did I react". Its version is not the
watermark for that toggle: an `EmojiReaction` is a snapshot at `version`, every transition of the
viewer's at or below it is already reflected, and live `ReactionUpdate`s for the viewer are applied
against `EmojiReaction.version` like any other actor's.

### Added

Chat muting, on `chat.v1.Chat`:

- `MuteChat(MuteChatRequest) returns (MuteChatResponse)` and
  `UnmuteChat(UnmuteChatRequest) returns (UnmuteChatResponse)`. Both results are `OK`, `DENIED`
  (not a member) and `NOT_FOUND`. Both responses carry `viewer_state` when `OK`, so the caller can
  apply the new state at its version without a refetch.
- `MuteState`, a required `oneof duration` of `google.protobuf.Timestamp until` or an empty
  `Forever`. A timed mute must end in the future or the server rejects it.
- `ViewerState`, holding `Settings.mute` and a `version` that advances by one on every real change.
  It is compared like `RosterSummary.version` — apply the greater, drop the rest — and it is
  private to the viewer, so it never moves the roster's version.
- `Metadata.viewer_state` (field 12), absent when the chat holds nothing about the viewer.
- `MetadataUpdate.ViewerStateChanged` (oneof case 3), which is how a mute made on another device
  arrives.
- `push.v1.ChatMetadata.muted` (field 4).

A Reporting service, in the new `flipcash.reporting.v1` package:

- `Report(ReportRequest) returns (ReportResponse)` over a required target `oneof` of `user_id`,
  `chat_id`, `message` or `blob_id`, plus an optional free-form `description` capped at 8192 bytes.
  A reported message travels with its chat, because `MessageId` is a per-chat sequence number.
- Reports are advisory. Nothing about the client's view changes, no outcome is reported back, and
  reporting the same target twice is a no-op that returns `OK`.

Redacted reads, so a viewer can be shown that a chat exists without being shown what it says:

- `messaging.v1.ViewMode`, with `FULL = 0`, `FULL_OR_REDACTED = 1` and `REDACTED = 2`. It is set on
  every read that returns a `Message` — `GetMessage`, `GetMessages`, `GetDelta`, `GetChat` for
  `last_message`, and a preview stream. `FULL = 0` is the contract that predates redaction, so a
  client that does not set the field behaves exactly as before.
- `messaging.v1.Message.redacted` (field 9), set on a copy that was redacted for the viewer. The
  content keeps its kind and structure but holds placeholders: text of the same script, length and
  line structure; media with its dimensions and blurhash; a reply with a placeholder body. Cash,
  system and deleted content are never redacted.
- `event.v1.StreamEventsRequest.Params.chat_preview`, a stream targeted at one group chat under a
  `ViewMode` for a server-fixed window, ending in `STREAM_EXPIRED`. Group chats only; a DM is
  `DENIED` whatever the viewer's standing.
- `StreamEventsResponse.Error.Code` gains `NOT_FOUND = 2` and `STREAM_EXPIRED = 3`.
- `Reactor.version` (field 3) and `GetReactorsResponse.version` (field 5).

### Changed

`blob.v1.BlobMetadata.download_url` (field 3) is no longer `required`. A redacted message's
renditions carry their intrinsic metadata — for an image, dimensions and blurhash — with no URL.
The blob is not readable by that viewer, so `GetBlobs` would not return one either.

Reactor lists are now ordered by `Reactor.version` descending, newest first. `reacted_ts` is display
only and no longer an ordering key; `GetReactorsRequest.options.order` is ignored and `page_size`
above 100 is clamped to 100.

### Upgrading

Three things need attention beyond the rename.

**Keep an emoji's version watermark after its count reaches 0.** The server retains the version
across an emoji emptying and being re-added, so a re-add always arrives above the removal. A client
that drops the `(message, emoji)` version when it stops rendering the emoji has nothing to reject a
delayed, lower-versioned `ADDED` with, and resurrects an emoji the server has already emptied. Hide
the entry, keep its version. A summary omits emptied emoji entirely, so once the watermark is
forgotten a refresh cannot restore it.

**Muted pushes are still delivered.** The server sends them so the client can store the message, and
flags them with `ChatMetadata.muted`; suppressing the notification is the client's job. Nothing is
sent when a timed mute lapses either, so the client owns that countdown. A mute is cleared
server-side when the caller leaves the chat.

**Redacted and unredacted copies of a chat are not one history.** A redacted copy is not a version of
the message — `event_sequence` still describes the underlying message — so a client that later reads
it unredacted replaces the placeholder because the read was unredacted, not because of a higher
sequence. Key the cache by the `ViewMode` the read was made under and keep the two apart. A client
catching up a redacted view must call `GetDelta` under the same mode it read the history under, and
must not offer to copy, quote or download a redacted message.

### Unchanged

`reacted_by_self` is the only field that changed number or type, and nothing was renumbered. The two
new `StreamEventsResponse.Error.Code` cases are appended after `DENIED` and `INVALID_TIMESTAMP`, so
a positional `rawValue` mapping over that enum does not shift. No service, RPC, message or enum case
was removed.

## 0.9.0

No contract change. Still synced to
[`flipcash2-protobuf-api@e1f4116c`](https://github.com/code-payments/flipcash2-protobuf-api/commit/e1f4116c499718401d002cf79ce64229149ee297).

### Added

- `Flipcash2ContractInfo`, in both Kotlin and Swift, carrying `VERSION` / `version` and
  `PROTO_COMMIT` / `protoCommit` for the upstream commit this package was generated from,
  plus `shortProtoCommit` and `isLocal`. A package built from `sync-protos.sh --local`
  reports `LOCAL` as its commit, so a consumer can tell a local contract build from a
  pinned one at runtime.

## 0.8.0

Synced to [`flipcash2-protobuf-api@e1f4116c`](https://github.com/code-payments/flipcash2-protobuf-api/commit/e1f4116c499718401d002cf79ce64229149ee297),
picking up [#102](https://github.com/code-payments/flipcash2-protobuf-api/pull/102).

`StartChat` gains a required idempotency key, carried by a new `chat.v1.IdempotencyKey` message.
Twenty added lines across two files, nothing removed and nothing renumbered — but this is not a free
upgrade, because the new field is required and 0.7.0 has no way to set it.

Group chat is still in flux. `StartChat` itself only arrived one version ago, in 0.7.0, and the
surface is still being iterated on, so expect it to keep moving. The bump to 0.8.0 tracks the pinned
contract advancing, not the feature settling — if you are integrating group chat, plan on taking
further versions rather than pinning this one and walking away.

### Added

- `chat.v1.IdempotencyKey`, a single `bytes value` (field 1) constrained to exactly 16 bytes:
  `min_len` and `max_len` are both 16, so a shorter or longer value fails validation rather than
  being padded or truncated. The key is minted and owned by the client, typically a random UUID, and
  is never exposed as the created chat's identity.

- `idempotency_key` on `chat.v1.StartChatRequest`, field 9,
  `[(validate.rules).message.required = true]`. It sits between the `parameters` oneof (field 1) and
  `auth` (field 10), both of which keep their numbers.

### Upgrading

Every `StartChat` call site has to set the key, and where it is minted decides whether the field does
anything. The server derives the created chat's identity from the caller and the key, so a retry
carrying the same key returns the chat the first attempt created, with result `OK`, instead of
creating a second one. The parameters are not part of that identity: a retry with a different title,
picture or rules still returns the original chat, unchanged. So the key is only worth something if it
survives a retry — mint it where the user's intent to create a chat begins and carry it down through
the retry path. A key generated inside the call, fresh on each attempt, passes validation and buys
nothing: the duplicate chat it was meant to prevent is exactly what you get.

### Unchanged

Nothing was renumbered. `StartChatResponse.Result` keeps all six of its cases in place
(`OK`, `DENIED`, `TITLE_MODERATED`, `PICTURE_BLOB_NOT_ACCEPTED`, `INVALID_RULES`,
`RULES_NOT_SATISFIED`), so a positional `rawValue` mapping over it does not shift. No existing field
changed number or type, and no service, RPC, message or enum case was removed.

## 0.7.0

Synced to [`flipcash2-protobuf-api@89b444bc`](https://github.com/code-payments/flipcash2-protobuf-api/commit/89b444bc4ae0d099dbaa90cc8b1b301398c94990),
picking up [#99](https://github.com/code-payments/flipcash2-protobuf-api/pull/99) and
[#100](https://github.com/code-payments/flipcash2-protobuf-api/pull/100).

One field is gone: `event.v1.ChatUpdate.new_messages`, field 2, now `reserved 2`. It has carried
`[deprecated = true]` since 0.1.0, and `events` has sat beside it as the sequenced replacement for
just as long, so a client already reading `events` is unaffected and one still falling back to
`new_messages` will not compile. Everything else is additive: four RPCs that let a client create a
group chat and move in and out of it, and roster changes delivered on the event stream.

### Removed

- `new_messages` on `event.v1.ChatUpdate`, field 2, previously `messaging.v1.MessageBatch`. The
  number is now `reserved`, so it cannot be reused and the wire format stays unambiguous for old
  clients. **Source-breaking for anyone still reading it.** Read new messages from `events`
  (field 6), which is contiguous, ordered, gap-detectable and catchable up through
  `Messaging.GetDelta` — none of which `new_messages` offered. Delete the fallback rather than
  porting it; there is nothing left for it to fall back to.

### Added

- Four RPCs on `service Chat`: `GetGroupChatFeed`, `StartChat`, `JoinChat` and `LeaveChat`. This is
  what makes `chat/v1/chat_service.proto` import `blob/v1/model.proto` and
  `moderation/v1/model.proto` for the first time, so anything compiling the chat service now needs
  both alongside it.

- `GetGroupChatFeed` reads the caller's group chats, ordered by last activity with the most recent
  first. `GetGroupChatFeedRequest` carries `query_options` (field 1) and required `auth` (field 10);
  `GetGroupChatFeedResponse` carries `result` (field 1, `OK`/`DENIED`/`NOT_FOUND`), up to 100 `chats`
  (field 2, `chat.v1.Metadata`), `paging_token` (field 3) and `has_more` (field 4).

  It has the same read contract as `GetDmChatFeed`, and the same reason for it: chats are ordered by
  a mutable key, so pagination alone cannot give a complete read. Open the event stream and start
  buffering `ChatUpdate` *before* the first call, page until `has_more` is false while echoing back
  the previous response's `paging_token`, then merge the buffered and ongoing updates onto the
  paginated set. `query_options` controls `page_size` only — ordering is not client-selectable, and
  the token is opaque and server-minted, so leave it unset on the first request and never construct
  one.

  One thing the DM feed does not have: a group's membership can change mid-read. Every page is served
  only for groups the caller is still a member of at the time of that page, so a group left between
  pages is simply absent and its removal arrives on the stream. A client treating the paginated set
  as authoritative without reconciling will show a chat it is no longer in.

  Group feed tokens are considerably larger than DM feed tokens, because the server carries the
  snapshot's remaining order inside the token rather than recomputing it per page. See the
  `PagingToken` change below.

- `StartChat` creates a chat. `StartChatRequest` has a required `parameters` oneof whose only arm
  today is `group` (field 1), plus required `auth` (field 10). `GroupChatParameters` carries `title`
  (field 1, 1–64 characters), optional `picture` (field 2, `blob.v1.BlobId` — the original the caller
  uploaded, which must be caller-owned and `READY`) and optional `rules` (field 3, the
  `chat.v1.Rules` added in 0.6.0; unset means no participation requirements, and the caller must
  satisfy whatever it does set).

  `StartChatResponse.result` (field 1) is `OK`, `DENIED`, `TITLE_MODERATED`,
  `PICTURE_BLOB_NOT_ACCEPTED`, `INVALID_RULES` or `RULES_NOT_SATISFIED`. `chat` (field 2) is set only
  on `OK` and carries the server-generated `chat_id` along with any picture renditions the server
  derived, so there is nothing to refetch. `flagged_category` (field 3,
  `moderation.v1.FlaggedCategory`) is the best-fit category that tripped moderation, set only on
  `TITLE_MODERATED` and `NONE` otherwise; it mirrors the Moderation service's vocabulary, so a client
  already rendering moderation categories can reuse that mapping.

- `JoinChat` and `LeaveChat` move the caller in and out of a chat's roster. Both requests take
  required `chat_id` (field 1) and `auth` (field 10). `JoinChatResponse.result` is
  `OK`/`DENIED`/`NOT_FOUND`/`RULES_NOT_SATISFIED`, with `chat` (field 2) set only on `OK`, giving the
  joined chat's metadata as the caller now sees it. `LeaveChatResponse.result` is
  `OK`/`DENIED`/`NOT_FOUND` and carries nothing else.

- `chat.v1.RosterUpdate` and `chat.v1.RosterUpdateBatch`. A `RosterUpdate` is one member joining or
  leaving — a required `kind` oneof of `member_joined` (field 1) or `member_left` (field 2), plus
  required `roster_summary` (field 10) holding the roster after that change. `RosterUpdateBatch`
  wraps 1–100 of them. Updates go to the chat's members, including the affected user's other
  devices, and are best-effort.

  They are convergent, not sequenced: they ride the event stream *outside* the gap-detected event
  log, and are applied by version as described on `RosterSummary` — a greater version than the one
  held means apply, lesser or equal means drop, so delivery order does not matter. A miss is not
  caught up via `GetDelta`; refetch the roster on a version that cannot be reconciled.

  `MemberJoined.member` (field 1) arrives with the profile hydrated, so a cached member list updates
  without a refetch. `MemberJoined.metadata` (field 2) is set **only when the joining member is the
  recipient** — that is the signal to insert the chat into your own list, from that snapshot. Version
  by the enclosing `RosterUpdate.roster_summary`, which is authoritative;
  `metadata.roster_summary` is not compared separately. `MemberLeft.user_id` (field 1) naming the
  recipient means the recipient is out and the chat should come off their list.

- `roster_updates` on `event.v1.ChatUpdate`, field 8, typed `chat.v1.RosterUpdateBatch`. Same
  convergent-overlay handling as `reaction_updates`, and the delivery path for everything above: a
  `MemberLeft` naming the recipient is how a group dropped between pages of a feed read gets
  reconciled.

### Changed

- `common.v1.PagingToken.value` raises its validation `max_len` from 128 to 16384. Same field, same
  number, bytes on the wire either way, and no generated API change — this is a server-side
  validation ceiling only. It is raised because `GetGroupChatFeed` packs the snapshot's remaining
  order into the token. Treat the token as an opaque blob and size any storage holding it for the new
  ceiling rather than the old one.

### Unchanged

Nothing was renumbered, and no existing result enum gained, lost or reordered a case — all four
`Result` enums in this release are on brand-new messages, so nothing positional shifted underneath
anyone. No existing field changed type, and no service, RPC or message other than `new_messages` was
removed. Apart from dropping that one fallback, the upgrade is additive.

## 0.6.0

Synced to [`flipcash2-protobuf-api@35f99814`](https://github.com/code-payments/flipcash2-protobuf-api/commit/35f9981400947921bbe2872be63b0bb77a569e34),
picking up six upstream changes: [#93](https://github.com/code-payments/flipcash2-protobuf-api/pull/93)
through [#98](https://github.com/code-payments/flipcash2-protobuf-api/pull/98).

Three fields were renamed in place. Nothing was renumbered, so the wire format is unchanged and an
old client keeps decoding new messages — but the generated accessors move, and upgrading will not
compile until you rename with them. Details under Changed.

### Changed

- `messaging.v1.EmojiReaction.sequence` and `messaging.v1.ReactionUpdate.sequence` are both now
  `version`. **Source-breaking.** Field numbers (5 and 6), types and semantics are untouched; the
  name was wrong for what the value does. It is a per-aggregate version advanced by one on every
  change, not a position in a sequence, and it was already documented as opaque and ordering-only.
  Swift `.sequence` becomes `.version`; Kotlin `getSequence()`/`setSequence` become
  `getVersion()`/`setVersion`.

  Keep applying reaction updates last-writer-wins by this value per (message, emoji), and per actor
  for `reacted_by_self`. It is still not the chat event sequence and still not gapless.

- `blob.v1.AccessContext.profile` is now `user_profile`, and the `scope` oneof gains a third arm.
  **Source-breaking twice over.** The rename keeps field number 2 and type `common.v1.UserId`, so
  Swift's oneof case `.profile` becomes `.userProfile` and Kotlin's `ScopeCase.PROFILE` becomes
  `ScopeCase.USER_PROFILE`. Separately, an exhaustive `switch` or `when` over `scope` needs the new
  `chat_profile` arm below. Code that only sets one arm sees the rename; code that reads the oneof
  exhaustively sees both.

### Added

- `chat_profile` on `blob.v1.AccessContext`, field 3, typed `common.v1.ChatId` — the third `scope`
  arm. It authorizes reading a chat's public profile picture, and only that: the blob must be a
  rendition of the chat's *current* picture, so renditions of a superseded picture stop resolving
  through it. That expiry is the difference from the `chat` scope, which does not narrow to one blob.

- `picture` on `chat.v1.Metadata`, field 9, typed `blob.v1.Media`. Group chats only, and optional.
  This is what makes `chat/v1/model.proto` import `blob/v1/model.proto` for the first time, so a
  build that compiles the chat package now needs the blob package alongside it.

- `roster_summary` on `chat.v1.Metadata`, field 10, typed `chat.v1.RosterSummary` and marked
  required. `RosterSummary` describes a chat's member list without containing it: `member_count`
  (field 1) is the roster's true size, where `Metadata.members` is only a subset for large group
  chats, and `version` (field 2) advances by one on every membership-record change — a join, a
  leave, and in future anything the chat records about a member, such as a role.

  `version` is opaque. Compare it against the last value you held: different means your cached member
  list may be stale and should be refetched. On a stream, apply the greater value and drop the rest,
  so delivery order stops mattering. There is no delta to fetch against it, only a refetch. It never
  moves for a profile change — profiles are hydrated fresh onto every response carrying a member.

- `rules` on `chat.v1.Metadata`, field 11, typed `chat.v1.Rules`. Group chats only, and unset means
  no participation requirements, so existing chats are unaffected.

  `Rules` splits into two independently optional classes: `listener` (field 1, up to 32) gates
  reading and joining, `speaker` (field 2, up to 32) gates sending. Empty `listener` means anyone can
  read and join; empty `speaker` means any member can send. All rules within a class must be
  satisfied, and speaker rules apply on top of listener rules — a user has to be able to listen
  before they can speak.

  `ListenerRules` and `SpeakerRules` are separate messages with identical `kind` oneofs, each
  requiring one of `minimum_balance` (field 1) or `staff` (field 2). `StaffRequirement` is empty and
  means `UserFlags.is_staff`. `MinimumBalanceRequirement` carries a required fiat `amount` and a
  `mints` list that is currently capped at one entry — empty applies the requirement across all
  mints, and the field is repeated only so more can be allowed later.

### Unchanged

No field or enum was renumbered, and no result enum gained, lost or reordered a case — the three
renames all keep their field numbers, and the new `chat_profile` arm appends at 3. No service, RPC or
message was removed, and no existing message changed the type of an existing field. Every break in
this release is a name your compiler will point at, not a value that silently means something else.

## 0.5.0

Synced to [`flipcash2-protobuf-api@797052dd`](https://github.com/code-payments/flipcash2-protobuf-api/commit/797052dd1070662f97407427665fd48967abfac6),
picking up three upstream changes: [#90](https://github.com/code-payments/flipcash2-protobuf-api/pull/90),
[#91](https://github.com/code-payments/flipcash2-protobuf-api/pull/91) and
[#92](https://github.com/code-payments/flipcash2-protobuf-api/pull/92).

### Added

- `message` on `push.v1.ChatMetadata`, field 3, typed `messaging.v1.Message`. A chat push now carries
  the message it is about, so a client can render or store it without a follow-up fetch.

  It is optional in practice as well as in type — the field comment says "if the push is for a
  message", and a `Message` whose `TextContent` approaches its 4096-character limit will not fit a
  4 KB push payload on either transport. Check `hasMessage` in Swift or `hasMessage()` in Kotlin and
  keep the fetch path as the fallback.

  How to merge one is already specified, on `Message.event_sequence` rather than here: ignore a copy
  whose `event_sequence` is at or below the version already held, otherwise insert or replace. That
  makes a pushed message, a `SendMessage` echo, and an event-stream delivery of the same message
  interchangeable, which is what lets a push be written straight into local storage.

- `action` on `intent.v1.ChatMetadata.TipDmPayment`, field 2, with a new nested `Action` enum —
  `DEFAULT = 0`, `SEND = 1`, `TIP = 2`. `DEFAULT` means infer from `location`, so a sender that
  leaves it unset keeps the behaviour it has today.

- `event.v1.ChatEvent` and `event.v1.ChatEventBatch`. A `ChatEvent` addresses an `Event` to a chat id
  with up to 1024 `exclude_user_ids`, and a batch holds up to 1024 of them. Forwarding an event to a
  chat's membership no longer requires the caller to expand it to user ids first.

### Changed

- `event.v1.ForwardEventsRequest.user_events` moved into a required `type` oneof alongside the new
  `chat_events`. **This is source-breaking for code that constructs or reads that request.** In Swift
  `userEvents` survives as a computed property but `hasUserEvents` is gone, `type` is a
  `OneOf_Type?`, and an exhaustive switch needs the new `.chatEvents` case; Kotlin gains
  `getTypeCase()`. Neither app calls this RPC — the only matches in either repo are inside a stale
  worktree's vendored generated code — so the break is real but currently unreachable.

- `push.v1.Payload` is now `@unchecked Sendable` backed by a copy-on-write `_StorageClass` in Swift,
  where it was a plain `Sendable` struct with stored properties. Reaching `messaging.v1.Message`
  through `ChatMetadata` put the message over SwiftProtobuf's threshold for indirect storage. Every
  property keeps its name and type, so consuming code compiles unchanged; what changes is that
  `Payload` heap-allocates and that its `Sendable` conformance is asserted rather than checked.

### Deprecated

- `sending_user_id` on `push.v1.ChatMetadata`. Read the sender from `message.sender_id` instead. It
  is deprecated by comment only, with no `[deprecated = true]` option, so neither language emits a
  warning and the server still populates it.

### Unchanged

Nothing was renumbered, and no result enum gained or reordered a case. `push.v1.ChatMetadata` keeps
fields 1 and 2 and appends 3; `TipDmPayment` keeps `location` on 1 and appends 2; and
`user_events` keeps field number 1 inside its new oneof, so `ForwardEventsRequest` is wire-compatible
and only its generated API moved. No service, RPC or message was removed.

## 0.4.1

No contract change. `flipcash2.lock` points at the same upstream commit as `0.4.0`, and the Swift
sources are untouched — protovalidate-kt generates Kotlin only, so Swift consumers have nothing to
gain from this release.

### Fixed

- `blob.v1.AccessContext` can be validated at all. Its `scope` oneof marks each arm `required`, and
  protovalidate-kt 0.1.1 emitted every arm's required check unguarded:

  ```kotlin
  Validators.checkRequired(scopeCase == ScopeCase.CHAT, "chat")?.let { violations += it }
  Validators.checkRequired(scopeCase == ScopeCase.PROFILE, "profile")?.let { violations += it }
  ```

  Setting `chat` then failed as `profile: value is required`, setting `profile` failed as
  `chat: value is required`, and setting neither failed as both. No `AccessContext` could pass
  client-side validation, which made `GetBlobsRequest.context` unusable: a caller that needed a
  scope had to validate the request before attaching one. 0.1.2 guards each arm's check on that arm
  being the selected one, and reports an unset oneof once, as
  `scope: exactly one field is required in oneof`.

  `AccessContextValidator.kt` is the only one of the 203 generated validators whose output moves —
  no other message in this contract has a `required` oneof arm.

## 0.4.0

Synced to [`flipcash2-protobuf-api@0b56e3cd`](https://github.com/code-payments/flipcash2-protobuf-api/commit/0b56e3cd9a9f380f86a09664f09695a2254d7b0a).

### Added

- `message_edit_window` and `message_delete_window` on `account.v1.UserFlags`, both
  `google.protobuf.Duration`, on fields 17 and 18. Each is the window after a message is created
  during which that message can still be edited or deleted.

  They are message-typed, so they carry explicit presence and an unset value is not a zero duration.
  Check `hasMessageEditWindow` / `hasMessageDeleteWindow` in Swift, or `hasMessageEditWindow()` in
  Kotlin, before reading either one. A server that has not set them leaves them absent, and reading
  the field directly would report a zero-length window rather than no configured window.

### Unchanged

Nothing existing changed. No services, RPCs, messages, or fields were removed or reshaped, no result
enum gained or reordered a case, and nothing was renumbered: `username_min_balance` keeps field 16,
and every field before it keeps its number. The upgrade from `0.3.0` is free for both languages.

## 0.3.0

No contract change. `flipcash2.lock` points at the same upstream commit as `0.2.0`, and the generated
Kotlin and Swift are unchanged. Swift consumers have nothing to gain from this release.

### Added

- The Kotlin artifact now ships R8 keep rules, at `META-INF/proguard/flipcash2-client-protocol.pro`:

  ```proguard
  -keepclassmembers class * extends com.google.protobuf.GeneratedMessageLite {
      <fields>;
  }
  ```

  protobuf-javalite ships no keep rules of its own, so until now every Android consumer had to
  write one, and the obvious `-keep class * extends GeneratedMessageLite { *; }` is far wider
  than javalite needs. javalite resolves *fields* reflectively — the schema built from
  `newMessageInfo` looks up `java.lang.reflect.Field` by the generated `<name>_` field — while
  builders and message methods are reached from ordinary call sites, so R8 traces those without
  help. `-keepclassmembers` also does not keep the class, so a message type nothing references is
  still removed entirely.

  On upgrading, an Android consumer can delete its own protobuf keep rules. Dropping the wide
  pair from `code-android-app` cut 25,542 live methods and 568 live classes, and moved its R8
  optimization score from 89.3% to 96.3%.

  The rule is deliberately not scoped to `com.codeinc.flipcash.gen.**`. The well-known types (`Any`, `Timestamp`,
  `Duration`, `Struct`) come from protobuf-javalite itself, and other dependencies ship generated
  messages with no rules of their own, so a package-scoped rule would leave those broken under R8
  full mode. Both contract packages ship identical rule text; R8 collapses them into one entry.

## 0.2.0

Synced to [`flipcash2-protobuf-api@0300d252`](https://github.com/code-payments/flipcash2-protobuf-api/commit/0300d252f35f3524e067aeef22382012c754902a).

### Added

- `SetMinDmChatInitFee` on the `profile.v1.Profile` service, setting the minimum fee another user
  must pay to initialize a DM chat with the caller. `SetMinDmChatInitFeeRequest` takes the new fee as
  a required `common.v1.FiatPaymentAmount` on field 1 and the usual required `common.v1.Auth` on
  field 10. It replaces whatever fee was already set rather than merging into it.

  `SetMinDmChatInitFeeResponse.Result` is a new enum: `OK`, `DENIED`, and `INVALID_AMOUNT`, the last
  covering an unsupported currency or an amount outside the allowed range.

- `min_dm_chat_init_fee` on `profile.v1.UserProfile`, a `common.v1.FiatPaymentAmount` on field 10.
  It is public, so it comes back for any user rather than only the caller, and it is unset when the
  user has not set a fee, in which case the server default applies.

Nothing existing changed. No field number or enum value moved, and `SetMinDmChatInitFeeResponse.Result`
is a new enum rather than a case added to an existing one, so upgrading from `0.1.0` needs no consumer
changes.

## 0.1.0

First release. The Flipcash contract is now generated once here and published for both platforms,
replacing the copies each app vendored and generated for itself.

- Kotlin, on Maven Central as `com.flipcash:flipcash2-client-protocol`, under
  `com.codeinc.flipcash.gen.*`.
- Swift, as the `Flipcash2ClientProtocol` module. The git tag is the SPM release.
