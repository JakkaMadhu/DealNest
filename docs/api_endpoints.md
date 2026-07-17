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
| POST | `/auth/forgot-password` | Send password reset email/OTP | ❌ |
| POST | `/auth/reset-password` | Reset password using token/OTP | ❌ |
| POST | `/auth/verify-email` | Verify email address via OTP or link | ❌ |

---

## 2. Users (`/api/v1/users`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/users/me` | Get the current authenticated user's profile | ✅ |
| PUT | `/users/me` | Update the current user's profile (name, bio, phone, avatar) | ✅ |
| PATCH | `/users/me/avatar` | Upload or update profile picture | ✅ |
| DELETE | `/users/me` | Deactivate the current user's account | ✅ |
| GET | `/users/{user_id}` | Get a public seller/user profile | ❌ |
| GET | `/users/{user_id}/listings` | Get all active listings by a specific user | ❌ |
| GET | `/users/{user_id}/reviews` | Get reviews/ratings for a seller | ❌ |
| POST | `/users/{user_id}/reviews` | Submit a review/rating for a seller | ✅ |
| POST | `/users/{user_id}/report` | Report a user for misconduct | ✅ |

---

## 3. Listings (`/api/v1/listings`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| POST | `/listings` | Create a new product listing | ✅ |
| GET | `/listings` | Browse/search listings (with filters, pagination, sorting) | ❌ |
| GET | `/listings/{listing_id}` | Get detailed info of a single listing | ❌ |
| PUT | `/listings/{listing_id}` | Update a listing (owner only) | ✅ |
| DELETE | `/listings/{listing_id}` | Delete a listing (owner only) | ✅ |
| PATCH | `/listings/{listing_id}/status` | Mark listing as sold/available/reserved | ✅ |
| POST | `/listings/{listing_id}/images` | Upload images for a listing | ✅ |
| DELETE | `/listings/{listing_id}/images/{image_id}` | Remove a specific image from a listing | ✅ |
| POST | `/listings/{listing_id}/report` | Report a listing (spam, scam, inappropriate) | ✅ |
| GET | `/listings/nearby` | Get listings near a location (lat/lng + radius) | ❌ |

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
| GET | `/chat/conversations` | Get all conversations for the current user | ✅ |
| POST | `/chat/conversations` | Start a new conversation (buyer → seller about a listing) | ✅ |
| GET | `/chat/conversations/{conversation_id}` | Get messages in a conversation (paginated) | ✅ |
| DELETE | `/chat/conversations/{conversation_id}` | Delete/archive a conversation | ✅ |

### WebSocket Endpoint

| Protocol | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| WS | `/ws/chat?token={jwt}` | Real-time bidirectional chat connection | ✅ (via query param) |

### WebSocket Message Format (JSON)

```json
// Client → Server (send message)
{
  "type": "send_message",
  "conversation_id": "uuid",
  "content": "Is this still available?",
  "message_type": "text"
}

// Server → Client (receive message)
{
  "type": "new_message",
  "message_id": "uuid",
  "conversation_id": "uuid",
  "sender_id": "uuid",
  "content": "Is this still available?",
  "message_type": "text",
  "created_at": "2026-07-17T12:00:00Z"
}

// Server → Client (typing indicator)
{
  "type": "typing",
  "conversation_id": "uuid",
  "user_id": "uuid",
  "is_typing": true
}
```

---

## 7. Notifications (`/api/v1/notifications`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| GET | `/notifications` | Get all notifications for the current user | ✅ |
| PATCH | `/notifications/{notification_id}/read` | Mark a notification as read | ✅ |
| PATCH | `/notifications/read-all` | Mark all notifications as read | ✅ |
| POST | `/notifications/register-device` | Register FCM device token for push notifications | ✅ |

---

## 8. Admin (`/api/v1/admin`)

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

---

## Summary

| Module | Endpoints |
| :--- | :--- |
| Auth | 7 |
| Users | 9 |
| Listings | 10 |
| Categories | 2 |
| Favorites | 3 |
| Chat (REST + WS) | 5 |
| Notifications | 4 |
| Admin | 15 |
| **Total** | **55** |

---

## Auth Legend

| Symbol | Meaning |
| :--- | :--- |
| ❌ | No authentication required (public) |
| ✅ | Requires valid JWT access token |
| 🔄 Refresh | Requires valid refresh token |
| 🔒 Admin | Requires JWT + admin role |
