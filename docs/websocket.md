# DealNest WebSocket API — Detailed Reference

> **Endpoint:** `WS /ws/chat?token={jwt_access_token}`
> **See also:** [api_endpoints.md](./api_endpoints.md) for the full REST API overview.

---

## Connection

**URL:** `ws://yourdomain.com/ws/chat?token={jwt_access_token}`

The JWT access token is passed as a **query parameter** because browsers and mobile WebSocket clients cannot set custom HTTP headers during the initial handshake.

### Connection Lifecycle

1. Client opens WS connection with a valid JWT access token
2. Server validates the token and registers the connection in the active pool
3. Client and server exchange JSON messages bidirectionally in real-time
4. On disconnect (network drop, app background, etc.), the server removes the connection from the active pool

### Reconnection Strategy

The **client** is responsible for reconnecting if the connection drops. On reconnect:
1. Re-open the WS connection with a fresh JWT token
2. Call `GET /chat/conversations/{conversation_id}` (REST) to fetch any messages missed during the disconnection window
3. Resume normal WebSocket operation

---

## message_id Lifecycle

> **Key Rule:** The client **never generates** a `message_id`. The server creates it when saving a message to the database and delivers it to the client via the `new_message` broadcast.

```
Buyer sends offer (no message_id)
        ↓
Server saves to DB → generates UUID as message_id
        ↓
Server broadcasts new_message to both users → message_id delivered here
        ↓
Client stores message_id in local state
        ↓
Seller taps Accept → client sends offer_response with that message_id
        ↓
Server looks up message by message_id → reads listing_id from offer_payload
        ↓
Server processes action, broadcasts offer_updated
```

This means `listing_id` only needs to be sent **once** (when the buyer sends the offer). All subsequent events reference the `message_id`, and the server resolves everything else from the database.

---

## Events — Full Reference

| # | Event | Direction | Category |
| :--- | :--- | :--- | :--- |
| 1 | `send_message` (text) | Client → Server | Messaging |
| 2 | `new_message` | Server → Client | Messaging |
| 3 | `typing` | Client ↔ Server | Messaging |
| 4 | `mark_read` | Client → Server | Messaging |
| 5 | `messages_read` | Server → Client | Messaging |
| 6 | `message_deleted` | Server → Client | Messaging |
| 7 | `send_message` (offer) | Client → Server | Offers |
| 8 | `offer_response` | Client → Server | Offers |
| 9 | `offer_updated` | Server → Client | Offers |
| 10 | `error` | Server → Client | System |

---

## 💬 Messaging Events

---

### EVENT 1 — `send_message` (Text)
**Direction:** Client → Server

Sent when a user types and submits a plain text message in a conversation.

**Input Parameters:**

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | ✅ | Must be `"send_message"` |
| `conversation_id` | UUID | ✅ | The conversation this message belongs to |
| `message_type` | string | ✅ | Must be `"text"` |
| `content` | string | ✅ | The text content of the message (max 2000 chars) |

**Server actions on receipt:**
1. Validates sender is a participant of the conversation
2. Saves message to DB, generates `message_id`
3. Broadcasts `new_message` to both participants
4. Sends FCM push notification to the recipient if they are offline

**Example:**
```json
{
  "type": "send_message",
  "conversation_id": "3f1a9c2e-...",
  "message_type": "text",
  "content": "Is this still available?"
}
```

---

### EVENT 2 — `new_message`
**Direction:** Server → Client

Broadcast to **both** participants whenever a new message (text or offer) is saved to the database. This is the **first and only place** the `message_id` is delivered to the client.

**Output Parameters:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"new_message"` |
| `message_id` | UUID | **Server-generated** unique ID — store this in local state, it is needed for offer responses and message deletions |
| `conversation_id` | UUID | The conversation this message belongs to |
| `sender_id` | UUID | User ID of the sender |
| `message_type` | string | `"text"` or `"offer"` |
| `content` | string \| null | Text content (`null` for offer-only messages with no note) |
| `offer` | object \| null | Present only when `message_type = "offer"` (see offer sub-fields below) |
| `created_at` | ISO 8601 string | Server timestamp when the message was saved |

**`offer` sub-fields** *(only present when `message_type = "offer"`)*:

| Field | Type | Description |
| :--- | :--- | :--- |
| `listing_id` | UUID | The listing this offer is placed on |
| `offered_price` | float | The buyer's offered price |
| `offer_status` | string | Always `"pending"` on first delivery |
| `listing_title` | string | Title of the listing (for rendering the offer card) |
| `listing_image_url` | string | Cover image URL of the listing |

**Example — text message:**
```json
{
  "type": "new_message",
  "message_id": "7c3d2a1f-...",
  "conversation_id": "3f1a9c2e-...",
  "sender_id": "9b4e7f0a-...",
  "message_type": "text",
  "content": "Is this still available?",
  "offer": null,
  "created_at": "2026-07-18T09:00:00Z"
}
```

**Example — offer message:**
```json
{
  "type": "new_message",
  "message_id": "offer_msg_456-...",
  "conversation_id": "3f1a9c2e-...",
  "sender_id": "9b4e7f0a-...",
  "message_type": "offer",
  "content": "Can we meet today?",
  "offer": {
    "listing_id": "laptop_123-...",
    "offered_price": 28000,
    "offer_status": "pending",
    "listing_title": "Dell Laptop i7 16GB",
    "listing_image_url": "https://cdn.dealnest.com/listings/laptop.jpg"
  },
  "created_at": "2026-07-18T09:00:00Z"
}
```

---

### EVENT 3 — `typing`
**Direction:** Client → Server → Client (relayed)

Sent while the user is actively typing. The server relays it to the other participant to show the typing indicator (`...`).

**Client guidance:** Debounce and send every ~2 seconds while typing. Send `is_typing: false` on input blur or after 3 seconds of inactivity.

**Input Parameters (Client → Server):**

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | ✅ | Must be `"typing"` |
| `conversation_id` | UUID | ✅ | The active conversation |
| `is_typing` | boolean | ✅ | `true` while typing, `false` when stopped |

**Output Parameters (Server → other Client):**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"typing"` |
| `conversation_id` | UUID | The conversation |
| `user_id` | UUID | The user who is typing |
| `is_typing` | boolean | `true` or `false` |

**Example:**
```json
// Client → Server
{ "type": "typing", "conversation_id": "3f1a9c2e-...", "is_typing": true }

// Server → other Client
{ "type": "typing", "conversation_id": "3f1a9c2e-...", "user_id": "9b4e7f0a-...", "is_typing": true }
```

---

### EVENT 4 — `mark_read`
**Direction:** Client → Server

Sent when the user opens or views a conversation. Marks all messages up to `last_read_message_id` as read, which decrements the conversation's unread badge count.

**Input Parameters:**

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | ✅ | Must be `"mark_read"` |
| `conversation_id` | UUID | ✅ | The conversation being viewed |
| `last_read_message_id` | UUID | ✅ | The most recent message the user has seen |

**Example:**
```json
{
  "type": "mark_read",
  "conversation_id": "3f1a9c2e-...",
  "last_read_message_id": "7c3d2a1f-..."
}
```

---

### EVENT 5 — `messages_read`
**Direction:** Server → Client

Broadcast to the **original sender** to update the "Seen ✓✓" tick on their messages. Triggered when the other participant sends a `mark_read` event.

**Output Parameters:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"messages_read"` |
| `conversation_id` | UUID | The conversation |
| `reader_id` | UUID | The user who just read the messages |
| `last_read_message_id` | UUID | The most recent message they have seen |
| `timestamp` | ISO 8601 string | Server timestamp of when they read it |

**Example:**
```json
{
  "type": "messages_read",
  "conversation_id": "3f1a9c2e-...",
  "reader_id": "b2f5d3c1-...",
  "last_read_message_id": "7c3d2a1f-...",
  "timestamp": "2026-07-18T09:05:00Z"
}
```

---

### EVENT 6 — `message_deleted`
**Direction:** Server → Client

Broadcast to all participants when a message is deleted for everyone via the REST endpoint `DELETE /chat/messages/{message_id}`. The client removes the bubble from the UI.

**Output Parameters:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"message_deleted"` |
| `conversation_id` | UUID | The conversation |
| `message_ids` | UUID[] | List of deleted message IDs (supports batch deletion) |
| `delete_type` | string | `"everyone"` — message is removed from all participants' screens |

**Example:**
```json
{
  "type": "message_deleted",
  "conversation_id": "3f1a9c2e-...",
  "message_ids": ["7c3d2a1f-...", "9a1b2c3d-..."],
  "delete_type": "everyone"
}
```

---

## 💰 Offer / Bargaining Events

> Offers are a **special message type** inside an existing chat conversation. No separate REST endpoints are needed — all offer actions flow through the same WebSocket connection.
>
> The `messages` table stores offer messages with `message_type = "offer"` and an `offer_payload` JSON column containing the price and status.

### Offer Message Types (stored in DB)

| `message_type` | Rendered in UI as |
| :--- | :--- |
| `offer` | Offer card with price + **Accept / Decline / Counter** buttons (shown to recipient only) |
| `offer_accepted` | ✅ Green card — *"Offer of ₹X accepted! Coordinate pickup via chat."* |
| `offer_rejected` | ❌ Red card — *"Offer declined."* |
| `offer_countered` | 🔄 Blue card — *"Counter offer: ₹X"* (new offer card sent back to original buyer) |
| `offer_withdrawn` | ⚫ Grey card — *"Offer was withdrawn."* |

---

### EVENT 7 — `send_message` (Offer)
**Direction:** Client → Server

Sent when the buyer taps "Make Offer" and submits a price inside the chat. The `message_id` does **not exist yet** at this point — the server generates it on save and returns it via a `new_message` broadcast.

**Input Parameters:**

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | ✅ | Must be `"send_message"` |
| `conversation_id` | UUID | ✅ | The active conversation |
| `message_type` | string | ✅ | Must be `"offer"` |
| `content` | string | ❌ | Optional note from the buyer (max 500 chars). Can be `null` if no note. |
| `offer.listing_id` | UUID | ✅ | The listing being negotiated |
| `offer.offered_price` | float | ✅ | The buyer's offered price (must be > 0) |

**Server actions on receipt:**
1. Validates that the sender is **not** the listing owner (buyers only)
2. Checks the listing is still `active` (offers rejected on `reserved` or `sold` items)
3. Saves message to DB with `message_type = "offer"`, generates a new `message_id`
4. Broadcasts `new_message` to both participants — this is when the client receives the `message_id`
5. Sends FCM push notification to the seller: *"[Buyer] offered ₹X for your [listing title]!"*

**Example:**
```json
{
  "type": "send_message",
  "conversation_id": "3f1a9c2e-...",
  "message_type": "offer",
  "content": "Can we meet today?",
  "offer": {
    "listing_id": "laptop_123-...",
    "offered_price": 28000
  }
}
```

> ⚠️ **Important:** After this, both clients receive a `new_message` broadcast containing the server-generated `message_id`. The client **must store** this `message_id` in local state — it is required for all `offer_response` events.

---

### EVENT 8 — `offer_response`
**Direction:** Client → Server

Sent when the seller (or buyer, for `withdraw`) acts on an offer bubble. The `message_id` here is the one received from the earlier `new_message` broadcast — the client does not generate it.

**Input Parameters:**

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | ✅ | Must be `"offer_response"` |
| `conversation_id` | UUID | ✅ | The active conversation |
| `message_id` | UUID | ✅ | ID of the original offer message *(received from `new_message` broadcast, not generated by client)* |
| `action` | string | ✅ | One of: `"accept"` \| `"reject"` \| `"counter"` \| `"withdraw"` |
| `counter_price` | float | ❌ | **Required only** when `action = "counter"` (must be > 0) |

**Who can perform each action:**

| Action | Who | Listing status after |
| :--- | :--- | :--- |
| `accept` | Seller only | Auto-set to `reserved` |
| `reject` | Seller only | Stays `active` |
| `counter` | Seller only | Stays `active`; new offer card sent to buyer |
| `withdraw` | Buyer only (their own offer) | Stays `active` |

**Server actions on receipt:**
1. Looks up the message by `message_id` in the DB
2. Reads `listing_id` from the message's `offer_payload` column
3. Validates permissions (only seller can accept/reject/counter; only buyer can withdraw)
4. Checks offer is still `pending` (rejects if already resolved)
5. Updates offer status in DB
6. **If `accept`:** automatically calls `PATCH /listings/{listing_id}/status → { "status": "reserved" }` — the seller does NOT need to do this manually
7. **If `counter`:** inserts a new `message_type = "offer"` message from the seller's side and broadcasts `new_message` to both users
8. Broadcasts `offer_updated` to both users

**Examples:**
```json
// Seller accepts
{
  "type": "offer_response",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "action": "accept"
}

// Seller rejects
{
  "type": "offer_response",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "action": "reject"
}

// Seller counters at ₹32,000
{
  "type": "offer_response",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "action": "counter",
  "counter_price": 32000
}

// Buyer withdraws their own offer
{
  "type": "offer_response",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "action": "withdraw"
}
```

---

### EVENT 9 — `offer_updated`
**Direction:** Server → Client (broadcast to **both** users)

Sent immediately after the server processes an `offer_response`. Updates the offer bubble UI state on both screens in real-time.

**Output Parameters:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"offer_updated"` |
| `conversation_id` | UUID | The conversation |
| `message_id` | UUID | ID of the original offer message that was acted on |
| `offer_status` | string | New status: `"accepted"` \| `"rejected"` \| `"countered"` \| `"withdrawn"` |
| `counter_price` | float \| null | Counter price — present only when `offer_status = "countered"`, otherwise `null` |
| `listing_status` | string \| null | New listing status — present only when `offer_status = "accepted"` (value: `"reserved"`), otherwise `null` |

**Examples:**
```json
// After accept
{
  "type": "offer_updated",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "offer_status": "accepted",
  "counter_price": null,
  "listing_status": "reserved"
}

// After reject
{
  "type": "offer_updated",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "offer_status": "rejected",
  "counter_price": null,
  "listing_status": null
}

// After counter
{
  "type": "offer_updated",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "offer_status": "countered",
  "counter_price": 32000,
  "listing_status": null
}

// After withdraw
{
  "type": "offer_updated",
  "conversation_id": "3f1a9c2e-...",
  "message_id": "offer_msg_456-...",
  "offer_status": "withdrawn",
  "counter_price": null,
  "listing_status": null
}
```

> **Note:** When `offer_status = "countered"`, the server also broadcasts a new `new_message` event with the counter as a fresh offer card — so the cycle repeats from the buyer's side.

---

## ⚙️ System Events

---

### EVENT 10 — `error`
**Direction:** Server → Client

Sent when a client event fails validation or authorization. The client should surface appropriate feedback to the user.

**Output Parameters:**

| Field | Type | Description |
| :--- | :--- | :--- |
| `type` | string | Always `"error"` |
| `code` | string | Machine-readable error code |
| `message` | string | Human-readable error description |
| `ref_event` | string \| null | The event `type` that triggered this error |

**Common Error Codes:**

| `code` | Cause |
| :--- | :--- |
| `UNAUTHORIZED` | JWT token is expired or invalid |
| `CONVERSATION_NOT_FOUND` | `conversation_id` does not exist or user is not a participant |
| `MESSAGE_NOT_FOUND` | `message_id` does not exist in the DB |
| `OFFER_ALREADY_RESOLVED` | Trying to respond to an offer that is already accepted or rejected |
| `LISTING_NOT_ACTIVE` | Trying to make an offer on a `reserved` or `sold` listing |
| `FORBIDDEN` | Seller making offer on own listing, or buyer trying to accept/reject |

**Example:**
```json
{
  "type": "error",
  "code": "OFFER_ALREADY_RESOLVED",
  "message": "This offer has already been accepted and cannot be modified.",
  "ref_event": "offer_response"
}
```

---

## Listing Status Reference

| Offer action | Listing status change | Who triggers it |
| :--- | :--- | :--- |
| Buyer sends offer | No change — stays `active` | — |
| Seller accepts | `active` → `reserved` (**automatic**, backend does it) | Server |
| Seller rejects | No change — stays `active` | — |
| Seller counters | No change — stays `active` | — |
| Buyer withdraws | No change — stays `active` | — |
| Physical handover done | `reserved` → `sold` (**manual**, seller taps "Mark as Sold") | Seller via REST `PATCH /listings/{id}/status` |
| Deal falls through | `reserved` → `active` (**manual**, seller reopens) | Seller via REST `PATCH /listings/{id}/status` |
