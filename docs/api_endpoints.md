# DealNest API Endpoints

Base URL: `/api/v1`

---

## 1. Authentication (`/api/v1/auth`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| POST | `/auth/register` | Register a new user account | ❌ |
| POST | `/auth/login` | Login and receive access + refresh tokens | ❌ |
| POST | `/auth/refresh` | Get a new access token using a refresh token | 🔄 Refresh |
| POST | `/auth/logout` | Invalidate the current refresh token | ✅ |
| POST | `/auth/verify-otp` | Verify OTP (for email verification & password reset) | ❌ |
| POST | `/auth/resend-otp` | Resend OTP if expired or not received | ❌ |
| POST | `/auth/forgot-password` | Send password reset OTP to email | ❌ |
| POST | `/auth/reset-password` | Reset password using verified OTP | ❌ |
| POST | `/auth/change-password` | Change password (requires current password) | ✅ |
| DELETE | `/auth/delete-account` | Permanently delete user account | ✅ |

---

## 2. Users (`/api/v1/users`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/users/me` | Get current user's profile (includes followers/following counts) | ✅ |
| PUT | `/users/me` | Update the current user's profile (name, bio, phone, avatar) | ✅ |
| PATCH | `/users/me/avatar` | Upload or update profile picture | ✅ |
| DELETE | `/users/me/avatar` | Delete profile picture (revert to default placeholder) | ✅ |
| PATCH | `/users/me/location` | Update user's current/default location (latitude, longitude, name) | ✅ |
| DELETE | `/users/me` | Deactivate the current user's account | ✅ |
| GET | `/users/{user_id}` | Get public seller profile (includes followers/following/listings counts) | ❌ |
| GET | `/users/{user_id}/listings` | Get all active listings by a specific user | ❌ |
| GET | `/users/{user_id}/reviews` | Get reviews/ratings for a seller | ❌ |
| POST | `/users/{user_id}/reviews` | Submit a review/rating for a seller | ✅ |
| PUT | `/users/reviews/{review_id}` | Edit an existing review (author only) | ✅ |
| DELETE | `/users/reviews/{review_id}` | Delete a review (author/owner only) | ✅ |
| POST | `/users/{user_id}/report` | Report a user for misconduct | ✅ |
| POST | `/users/{user_id}/follow` | Follow a seller | ✅ |
| DELETE | `/users/{user_id}/follow` | Unfollow a seller | ✅ |
| GET | `/users/{user_id}/follow/status` | Check if the current user follows this seller | ✅ |
| GET | `/users/{user_id}/followers` | Get list of followers for a specific seller (paginated) | ❌ |
| GET | `/users/{user_id}/following` | Get list of users a specific seller/user follows (paginated) | ❌ |
| POST | `/users/{user_id}/block` | Block a user (harassment, spam prevention) | ✅ |
| DELETE | `/users/{user_id}/block` | Unblock a user | ✅ |
| GET | `/users/me/blocked` | Get list of currently blocked users (paginated) | ✅ |

---

## 3. Listings (`/api/v1/listings`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| POST | `/listings` | Create a new product listing | ✅ |
| GET | `/listings` | Browse/search listings (with filters, pagination, sorting) | ❌ |
| GET | `/listings/feed/following` | Get personalized home feed of listings from followed sellers | ✅ |
| GET | `/listings/recently-viewed` | Get list of recently viewed listings for the current user | ✅ |
| DELETE | `/listings/recently-viewed` | Clear recently viewed listings history for the current user | ✅ |
| GET | `/listings/{listing_id}` | Get detailed info of a single listing | ❌ |
| PUT | `/listings/{listing_id}` | Update a listing (owner only) | ✅ |
| DELETE | `/listings/{listing_id}` | Delete a listing (owner only) | ✅ |
| PATCH | `/listings/{listing_id}/status` | Mark listing as sold/available/reserved | ✅ |
| GET | `/listings/{listing_id}/analytics` | Get real-time views, favorites, chats, and offers counts (owner only) | ✅ |
| POST | `/listings/{listing_id}/images` | Upload images for a listing | ✅ |
| PUT | `/listings/{listing_id}/images/{image_id}` | Replace a specific image in a listing (owner only) | ✅ |
| DELETE | `/listings/{listing_id}/images/{image_id}` | Remove a specific image from a listing | ✅ |
| PATCH | `/listings/{listing_id}/images/order` | Reorder images (change display sequence/cover image) | ✅ |
| POST | `/listings/{listing_id}/report` | Report a listing (spam, scam, inappropriate) | ✅ |

### Query Parameters for `GET /listings`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `q` | string | Search keyword (title, description) |
| `category_id` | int | Filter by category |
| `min_price` | float | Minimum price |
| `max_price` | float | Maximum price |
| `condition` | string | `new` / `like_new` / `used` / `damaged` |
| `latitude` | float | User's latitude for location-based search |
| `longitude` | float | User's longitude for location-based search |
| `radius_km` | float | Search radius in kilometers |
| `sort_by` | string | `newest` / `price_asc` / `price_desc` / `nearest` |
| `page` | int | Page number (default: 1) |
| `limit` | int | Results per page (default: 20, max: 50) |

---

## 4. Categories (`/api/v1/categories`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/categories` | Get all product categories | ❌ |
| GET | `/categories/{category_id}` | Get a single category with its listings count | ❌ |

---

## 5. Favorites / Wishlist (`/api/v1/favorites`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/favorites` | Get the current user's saved/favorited listings | ✅ |
| POST | `/favorites/{listing_id}` | Add a listing to favorites | ✅ |
| DELETE | `/favorites/{listing_id}` | Remove a listing from favorites | ✅ |

---

## 6. Chat / Conversations (`/api/v1/chat`)

### REST Endpoints

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/chat/conversations` | Get all conversations for the current user (includes individual unread counts) | ✅ |
| GET | `/chat/conversations/unread-count` | Get total unread message count across all conversations | ✅ |
| POST | `/chat/conversations` | Start a new conversation (buyer → seller about a listing) | ✅ |
| GET | `/chat/conversations/{conversation_id}` | Get messages in a conversation (paginated) | ✅ |
| DELETE | `/chat/conversations/{conversation_id}` | Delete/archive a conversation | ✅ |
| DELETE | `/chat/messages/{message_id}` | Delete a single message (delete for me / unsend for everyone) | ✅ |
| POST | `/chat/messages/delete-batch` | Delete multiple messages in batch (delete for me / everyone) | ✅ |
| PATCH | `/chat/conversations/{conversation_id}/mute` | Mute or unmute push notifications for a specific chat | ✅ |

### WebSocket Endpoint

| Protocol | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| WS | `/ws/chat?token={jwt}` | Real-time bidirectional chat connection | ✅ (via query param) |

### WebSocket Events Overview

All events are JSON messages exchanged over the single WS connection above.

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

> 📄 For full input/output parameter tables, JSON examples, server processing steps, and error codes — see the dedicated **[WebSocket Reference →](./websocket.md)**


## 7. Notifications (`/api/v1/notifications`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/notifications` | Get all notifications for the current user | ✅ |
| PATCH | `/notifications/{notification_id}/read` | Mark a notification as read | ✅ |
| PATCH | `/notifications/read-all` | Mark all notifications as read | ✅ |
| DELETE | `/notifications/{notification_id}` | Delete/dismiss a single notification | ✅ |
| DELETE | `/notifications` | Delete/dismiss all notifications (clear history) | ✅ |
| POST | `/notifications/register-device` | Register FCM device token for push notifications | ✅ |

## 8. Search Utilities (`/api/v1/search`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/search/suggestions` | Get keyword suggestions matching a query prefix | ❌ |
| GET | `/search/trending` | Get list of currently popular search terms | ❌ |

### Query Parameters for `GET /search/suggestions`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `q` | string | Prefix query (e.g. `iph`) |
| `limit` | int | Max suggestions to return (default: 5) |

---

## 9. Admin (`/api/v1/admin`)

> All admin endpoints require **admin role** authentication.

### Dashboard & Analytics

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/admin/dashboard/stats` | Platform overview (total users, listings, reports, revenue) | 🔒 Admin |
| GET | `/admin/dashboard/activity` | Recent platform activity feed | 🔒 Admin |
| GET | `/admin/dashboard/charts` | Time-series data for charts (new users, listings per day/week) | 🔒 Admin |

### User Management

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/admin/users` | List all users (paginated, searchable, filterable) | 🔒 Admin |
| GET | `/admin/users/{user_id}` | Get detailed user info (with listings, reports, activity) | 🔒 Admin |
| PATCH | `/admin/users/{user_id}/status` | Suspend / ban / activate a user | 🔒 Admin |
| DELETE | `/admin/users/{user_id}` | Permanently delete a user account | 🔒 Admin |

### Listing Management

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/admin/listings` | List all listings (paginated, filterable by status) | 🔒 Admin |
| GET | `/admin/listings/{listing_id}` | Get detailed listing info | 🔒 Admin |
| PATCH | `/admin/listings/{listing_id}/status` | Approve / reject / remove a listing | 🔒 Admin |
| DELETE | `/admin/listings/{listing_id}` | Permanently delete a listing | 🔒 Admin |

### Reports & Moderation

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/admin/reports` | List all reports (filterable: pending, resolved, dismissed) | 🔒 Admin |
| GET | `/admin/reports/{report_id}` | Get full report details with context | 🔒 Admin |
| PATCH | `/admin/reports/{report_id}` | Resolve or dismiss a report (with admin action taken) | 🔒 Admin |

### Category Management

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| POST | `/admin/categories` | Create a new product category | 🔒 Admin |
| PUT | `/admin/categories/{category_id}` | Update a category (name, icon, order) | 🔒 Admin |
| DELETE | `/admin/categories/{category_id}` | Delete a category | 🔒 Admin |

### Announcements

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| POST | `/admin/announcements` | Send a push notification to all users | 🔒 Admin |
| GET | `/admin/announcements` | List past announcements | 🔒 Admin |
| PUT | `/admin/announcements/{announcement_id}` | Update an in-app announcement | 🔒 Admin |
| DELETE | `/admin/announcements/{announcement_id}` | Delete/retract an announcement (removes from users' feeds) | 🔒 Admin |

---

## 10. System / Metadata

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/health` | Check backend server & dependency health (DB, Redis) | ❌ |
| GET | `/version` | Get currently deployed API version and commit hash | ❌ |

---

## Summary

| Module | Endpoints |
| :--- | :--- |
| Auth | 10 |
| Users | 21 |
| Listings | 15 |
| Categories | 2 |
| Favorites | 3 |
| Search Utilities | 2 |
| Chat REST | 8 |
| Chat WebSocket events | 10 (6 messaging + 3 offer + 1 system) |
| Notifications | 6 |
| Admin | 17 |
| System / Metadata | 2 |
| **Total REST** | **86** |

---

## Auth Legend

| Symbol | Meaning |
| :--- | :--- |
| ❌ | No authentication required (public) |
| ✅ | Requires valid JWT access token |
| 🔄 Refresh | Requires valid refresh token |
| 🔒 Admin | Requires JWT + admin role |
