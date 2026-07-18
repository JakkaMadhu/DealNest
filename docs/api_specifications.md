# DealNest REST API Specifications

This document provides detailed input/output specifications, schemas, parameters, and status codes for all **86 REST API endpoints** in the DealNest platform.

**Base URL:** `/api/v1`

---

## Table of Contents
1. [Authentication (`/auth`)](#1-authentication-auth)
2. [Users (`/users`)](#2-users-users)
3. [Listings (`/listings`)](#3-listings-listings)
4. [Categories (`/categories`)](#4-categories-categories)
5. [Favorites (`/favorites`)](#5-favorites-favorites)
6. [Chat & Conversations (`/chat`)](#6-chat--conversations-chat)
7. [Notifications (`/notifications`)](#7-notifications-notifications)
8. [Search Utilities (`/search`)](#8-search-utilities-search)
9. [Admin Panel (`/admin`)](#9-admin-panel-admin)
10. [System & Health (`/`)](#10-system--health)

---

## 1. Authentication (`/auth`)

### 1.1 POST `/auth/send-otp`
* **Description:** Send a login/signup OTP via email or phone. If the user does not exist, a new profile is automatically created in a pending onboarding state. The backend detects if the `identifier` is an email or a phone number.
* **Auth Required:** ❌ No
* **Request Body (JSON):**
  ```json
  {
    "identifier": "user@example.com" 
  }
  ```
  *(Note: `identifier` can be an email address or a phone number with country code, e.g., `"+919876543210"`)*
* **Response (200 OK):**
  ```json
  {
    "message": "OTP has been sent."
  }
  ```
* **Error Responses:**
  * `400 Bad Request` (Invalid email or phone format).

### 1.2 POST `/auth/login`
* **Description:** Verify the OTP sent to log in. Returns JWT tokens and a flag indicating if this is a newly registered user who requires onboarding.
* **Auth Required:** ❌ No
* **Request Body (JSON):**
  ```json
  {
    "identifier": "user@example.com",
    "otp": "123456"
  }
  ```
  *(Note: `identifier` must match the email/phone entered in the `send-otp` step)*
* **Response (200 OK):**
  ```json
  {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "d8e9f0a1...",
    "token_type": "bearer",
    "is_new_user": true,
    "user": {
      "id": "a6b18c0d-e2f4-4321-8765-abcdef123456",
      "email": "user@example.com",
      "phone": null,
      "name": null,
      "is_verified": true,
      "role": "user"
    }
  }
  ```
  *(Note: If `is_new_user` is `true`, the frontend must redirect the client to the onboarding screen to fill in their name and save it via `PUT /users/me`)*
* **Error Responses:**
  * `400 Bad Request` (Invalid or expired OTP).

### 1.3 POST `/auth/resend-otp`
* **Description:** Resend OTP to email/phone.
* **Auth Required:** ❌ No
* **Request Body (JSON):**
  ```json
  {
    "identifier": "user@example.com"
  }
  ```
  *(Note: `identifier` can be an email or phone number)*
* **Response (200 OK):**
  ```json
  {
    "message": "OTP resent successfully."
  }
  ```

### 1.4 POST `/auth/refresh`
* **Description:** Rotate tokens to obtain a new short-lived access token.
* **Auth Required:** 🔄 Refresh Token required
* **Request Body (JSON):**
  ```json
  {
    "refresh_token": "d8e9f0a1..."
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "new_d8e9f0a1...",
    "token_type": "bearer"
  }
  ```
* **Error Responses:**
  * `401 Unauthorized` (Invalid/expired refresh token).

### 1.5 POST `/auth/logout`
* **Description:** Invalidate the user's refresh token on the server.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "refresh_token": "d8e9f0a1..."
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "Successfully logged out."
  }
  ```

### 1.6 DELETE `/auth/delete-account`
* **Description:** Permanently delete the user's account data.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Account successfully deleted."
  }
  ```



---

## 2. Users (`/users`)

### 2.1 GET `/users/me`
* **Description:** Retrieve current user's full private profile.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "id": "a6b18c0d-e2f4-4321-8765-abcdef123456",
    "email": "user@example.com",
    "name": "John Doe",
    "bio": "Tech enthusiast and P2P trader.",
    "phone": "+919876543210",
    "avatar_url": "https://cdn.dealnest.com/avatars/johndoe.jpg",
    "is_verified": true,
    "location": {
      "latitude": 12.9716,
      "longitude": 77.5946,
      "name": "Bengaluru, Karnataka"
    },
    "followers_count": 42,
    "following_count": 18,
    "listings_count": 7,
    "created_at": "2026-01-15T08:30:00Z"
  }
  ```

### 2.2 PUT `/users/me`
* **Description:** Update core profile details and link the secondary contact identifier (email or phone) that is currently set to `null` in the user's profile.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "name": "John D. Doe",
    "bio": "Selling top quality tech gadgets.",
    "email": "user_alternative@example.com",
    "phone": "+919876543222"
  }
  ```
  *(Note: All fields are optional. This allows a user who signed up with a phone number to link their email, or vice-versa. Changing an already verified primary identifier requires OTP verification via the authentication module; this endpoint only permits initial linking of unpopulated fields)*
* **Response (200 OK):** (Returns updated User profile schema identical to 2.1)

### 2.3 PATCH `/users/me/avatar`
* **Description:** Upload/update profile picture.
* **Auth Required:** ✅ Access Token required
* **Request Body (Multipart Form-Data):**
  * `file`: (Binary image file)
* **Response (200 OK):**
  ```json
  {
    "message": "Avatar uploaded successfully.",
    "avatar_url": "https://cdn.dealnest.com/avatars/johndoe_updated.jpg"
  }
  ```

### 2.4 DELETE `/users/me/avatar`
* **Description:** Revert profile picture back to system placeholder.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Avatar deleted. Reset to placeholder.",
    "avatar_url": "https://cdn.dealnest.com/avatars/placeholder.png"
  }
  ```

### 2.5 PATCH `/users/me/location`
* **Description:** Update user's current or default location. If `name` is omitted, the backend automatically performs reverse geocoding on the coordinates via the geolocation service to generate the address name.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "latitude": 13.0827,
    "longitude": 80.2707,
    "name": "Chennai, Tamil Nadu"
  }
  ```
  *(Note: `name` is optional. If `null`, the server automatically reverse-geocodes the coordinates into a human-readable location name (e.g. "Chennai, Tamil Nadu") before saving)*
* **Response (200 OK):**
  ```json
  {
    "message": "Location updated successfully.",
    "location": {
      "latitude": 13.0827,
      "longitude": 80.2707,
      "name": "Chennai, Tamil Nadu"
    }
  }
  ```

### 2.6 DELETE `/users/me`
* **Description:** Soft-delete/deactivate the user's account.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Account successfully deactivated. You can reactivate by logging in within 30 days."
  }
  ```

### 2.7 GET `/users/{user_id}`
* **Description:** Get public profile details of a seller.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "id": "a6b18c0d-e2f4-4321-8765-abcdef123456",
    "name": "John Doe",
    "bio": "Tech enthusiast and P2P trader.",
    "avatar_url": "https://cdn.dealnest.com/avatars/johndoe.jpg",
    "is_verified": true,
    "avg_rating": 4.8,
    "followers_count": 42,
    "following_count": 18,
    "listings_count": 7,
    "created_at": "2026-01-15T08:30:00Z"
  }
  ```

### 2.8 GET `/users/{user_id}/listings`
* **Description:** Fetch all listings published by a specific seller (supports status filter).
* **Auth Required:** ❌ No
* **Query Parameters:**
  * `status` (string, optional: `"active"`, `"sold"`, `"reserved"`. Defaults to `"active"`)
  * `page` (int, default: 1), `limit` (int, default: 20)
* **Response (200 OK):**
  ```json
  {
    "listings": [
      {
        "id": "e5d6c7b8-a9f0...",
        "title": "iPhone 15 Pro Max",
        "price": 85000.0,
        "status": "active",
        "cover_image_url": "https://cdn.dealnest.com/listings/iphone.jpg"
      }
    ],
    "total": 1,
    "page": 1,
    "limit": 20
  }
  ```

### 2.9 GET `/users/{user_id}/reviews`
* **Description:** Fetch reviews left for a seller.
* **Auth Required:** ❌ No
* **Query Parameters:**
  * `page` (int, default: 1), `limit` (int, default: 20)
* **Response (200 OK):**
  ```json
  {
    "reviews": [
      {
        "id": "r1b2c3d4-...",
        "reviewer": {
          "id": "xyz-...",
          "name": "Alice Smith"
        },
        "rating": 5,
        "comment": "Fast and honest transaction!",
        "created_at": "2026-05-10T11:45:00Z"
      }
    ],
    "avg_rating": 5.0,
    "total": 1
  }
  ```

### 2.10 POST `/users/{user_id}/reviews`
* **Description:** Review/rate a seller.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "rating": 5,
    "comment": "Excellent communication, highly recommended!"
  }
  ```
* **Response (201 Created):**
  ```json
  {
    "message": "Review submitted successfully.",
    "review_id": "r1b2c3d4-..."
  }
  ```

### 2.11 PUT `/users/reviews/{review_id}`
* **Description:** Edit a review.
* **Auth Required:** ✅ Access Token required (Review author only)
* **Request Body (JSON):**
  ```json
  {
    "rating": 4,
    "comment": "Good trade, but transaction was slightly delayed."
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "Review updated successfully."
  }
  ```

### 2.12 DELETE `/users/reviews/{review_id}`
* **Description:** Delete a review.
* **Auth Required:** ✅ Access Token required (Review author or admin only)
* **Response (200 OK):**
  ```json
  {
    "message": "Review deleted successfully."
  }
  ```

### 2.13 POST `/users/{user_id}/report`
* **Description:** Flag a user for scam/abuse/spam.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "reason": "scam", 
    "description": "Seller tried to request payment offline prior to delivery."
  }
  ```
  *(Note: `reason` is one of `"scam"`, `"abuse"`, `"spam"`, `"other"`)*
* **Response (201 Created):**
  ```json
  {
    "message": "User report submitted successfully. Action will be reviewed by moderation."
  }
  ```

### 2.14 POST `/users/{user_id}/follow`
* **Description:** Follow a seller to get listings in follow-feed.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Successfully followed user."
  }
  ```

### 2.15 DELETE `/users/{user_id}/follow`
* **Description:** Unfollow a seller.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Successfully unfollowed user."
  }
  ```

### 2.16 GET `/users/{user_id}/follow/status`
* **Description:** Check if current user follows target seller.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "is_following": true
  }
  ```

### 2.17 GET `/users/{user_id}/followers`
* **Description:** Paginated list of user's followers.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "followers": [
      { "id": "uuid-...", "name": "Alice Smith", "avatar_url": "..." }
    ],
    "total": 1
  }
  ```

### 2.18 GET `/users/{user_id}/following`
* **Description:** Paginated list of users followed by target user.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "following": [
      { "id": "uuid-...", "name": "Bob Green", "avatar_url": "..." }
    ],
    "total": 1
  }
  ```

### 2.19 POST `/users/{user_id}/block`
* **Description:** Block a user to prevent chat/interactions.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "User has been blocked."
  }
  ```

### 2.20 DELETE `/users/{user_id}/block`
* **Description:** Unblock a user.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "User has been unblocked."
  }
  ```

### 2.21 GET `/users/me/blocked`
* **Description:** Get all users blocked by the current user.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "blocked_users": [
      { "id": "uuid-...", "name": "Annoying Buyer", "blocked_at": "2026-07-10T12:00:00Z" }
    ],
    "total": 1
  }
  ```

---

## 3. Listings (`/listings`)

### 3.1 POST `/listings`
* **Description:** List a new item for sale.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "title": "MacBook Air M2 2023",
    "description": "Mint condition, 8GB unified memory, 256GB SSD. Battery health 98%.",
    "price": 82000.0,
    "category_id": 4,
    "condition": "like_new",
    "latitude": 12.9716,
    "longitude": 77.5946,
    "location_name": "Indiranagar, Bengaluru"
  }
  ```
  *(Note: `condition` is `"new"`, `"like_new"`, `"used"`, or `"damaged"`)*
* **Response (201 Created):**
  ```json
  {
    "message": "Listing created successfully.",
    "listing_id": "laptop_123-e2f4-4321..."
  }
  ```

### 3.2 GET `/listings`
* **Description:** Search and browse listings with filters, geodistance, and sorting.
* **Auth Required:** ❌ No
* **Query Parameters:** (See README for list of keys: `q`, `category_id`, `min_price`, `max_price`, `condition`, `latitude`, `longitude`, `radius_km`, `sort_by`, `page`, `limit`)
* **Response (200 OK):**
  ```json
  {
    "listings": [
      {
        "id": "laptop_123-e2f4-4321...",
        "title": "MacBook Air M2 2023",
        "price": 82000.0,
        "condition": "like_new",
        "status": "active",
        "location_name": "Indiranagar, Bengaluru",
        "distance_km": 1.2,
        "cover_image_url": "https://cdn.dealnest.com/listings/macbook.jpg",
        "created_at": "2026-07-18T10:00:00Z"
      }
    ],
    "total": 1,
    "page": 1,
    "limit": 20
  }
  ```

### 3.3 GET `/listings/feed/following`
* **Description:** Chronological feed of listings published by users followed by the current user.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):** Same structure as 3.2, with no distance calculations unless location parameters are provided.

### 3.4 GET `/listings/recently-viewed`
* **Description:** Get the current user's history of viewed listings.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):** List of listing summaries.

### 3.5 DELETE `/listings/recently-viewed`
* **Description:** Clear viewing history.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Recently viewed history cleared."
  }
  ```

### 3.6 GET `/listings/{listing_id}`
* **Description:** Full details of a single listing.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "id": "laptop_123-e2f4-4321...",
    "title": "MacBook Air M2 2023",
    "description": "Mint condition, 8GB unified memory, 256GB SSD. Battery health 98%.",
    "price": 82000.0,
    "condition": "like_new",
    "status": "active",
    "location": {
      "latitude": 12.9716,
      "longitude": 77.5946,
      "name": "Indiranagar, Bengaluru"
    },
    "seller": {
      "id": "a6b18c0d-e2f4...",
      "name": "John Doe",
      "avg_rating": 4.8
    },
    "category": { "id": 4, "name": "Electronics" },
    "images": [
      { "id": "img1-...", "url": "https://cdn.dealnest.com/listings/macbook.jpg", "order": 0 }
    ],
    "views_count": 142,
    "favorites_count": 12,
    "created_at": "2026-07-18T10:00:00Z"
  }
  ```

### 3.7 PUT `/listings/{listing_id}`
* **Description:** Update a listing's metadata.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Request Body (JSON):** Same schema as POST `/listings` (3.1)
* **Response (200 OK):** Updated listing details.

### 3.8 DELETE `/listings/{listing_id}`
* **Description:** Delete a listing.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Response (200 OK):**
  ```json
  {
    "message": "Listing deleted successfully."
  }
  ```

### 3.9 PATCH `/listings/{listing_id}/status`
* **Description:** Manually change listing status.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Request Body (JSON):**
  ```json
  {
    "status": "sold"
  }
  ```
  *(Note: `status` can be `"active"`, `"reserved"`, or `"sold"`)*
* **Response (200 OK):**
  ```json
  {
    "message": "Listing status updated to sold."
  }
  ```

### 3.10 GET `/listings/{listing_id}/analytics`
* **Description:** Fetch metrics for the seller's dashboard.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Response (200 OK):**
  ```json
  {
    "views": 142,
    "favorites": 12,
    "chats_initiated": 4,
    "offers_received": 2
  }
  ```

### 3.11 POST `/listings/{listing_id}/images`
* **Description:** Upload images for a listing.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Request Body (Multipart Form-Data):**
  * `files`: (Array of binary images)
* **Response (201 Created):**
  ```json
  {
    "message": "Images uploaded successfully.",
    "images": [
      { "id": "img2-...", "url": "https://cdn.dealnest.com/listings/macbook_side.jpg", "order": 1 }
    ]
  }
  ```

### 3.12 PUT `/listings/{listing_id}/images/{image_id}`
* **Description:** Replace a specific listing image.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Request Body (Multipart Form-Data):**
  * `file`: (Binary image file)
* **Response (200 OK):**
  ```json
  {
    "message": "Image replaced successfully.",
    "image": { "id": "img2-...", "url": "https://cdn.dealnest.com/listings/macbook_new.jpg", "order": 1 }
  }
  ```

### 3.13 DELETE `/listings/{listing_id}/images/{image_id}`
* **Description:** Delete a specific image from a listing.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Response (200 OK):**
  ```json
  {
    "message": "Image removed from listing."
  }
  ```

### 3.14 PATCH `/listings/{listing_id}/images/order`
* **Description:** Reorder images. The image at `order: 0` is the listing cover image.
* **Auth Required:** ✅ Access Token required (Owner only)
* **Request Body (JSON):**
  ```json
  [
    { "image_id": "img2-...", "order": 0 },
    { "image_id": "img1-...", "order": 1 }
  ]
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "Image display order updated."
  }
  ```

### 3.15 POST `/listings/{listing_id}/report`
* **Description:** Flag listing as spam, scam, or inappropriate.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "reason": "scam",
    "description": "Counterfeit laptop advertised as authentic."
  }
  ```
* **Response (201 Created):**
  ```json
  {
    "message": "Listing reported successfully."
  }
  ```

---

## 4. Categories (`/categories`)

### 4.1 GET `/categories`
* **Description:** Fetch all product categories.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  [
    { "id": 1, "name": "Mobile Phones", "icon_slug": "phone-portrait", "order_index": 0 },
    { "id": 2, "name": "Cars & Bikes", "icon_slug": "car", "order_index": 1 },
    { "id": 4, "name": "Electronics", "icon_slug": "laptop", "order_index": 2 }
  ]
  ```

### 4.2 GET `/categories/{category_id}`
* **Description:** Get a single category details with listing counts.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "id": 4,
    "name": "Electronics",
    "icon_slug": "laptop",
    "active_listings_count": 3482
  }
  ```

---

## 5. Favorites (`/favorites`)

### 5.1 GET `/favorites`
* **Description:** Get user's wishlisted items.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):** Same structure as `/listings` summary arrays.

### 5.2 POST `/favorites/{listing_id}`
* **Description:** Add a listing to favorites.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Added to favorites."
  }
  ```

### 5.3 DELETE `/favorites/{listing_id}`
* **Description:** Remove a listing from favorites.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Removed from favorites."
  }
  ```

---

## 6. Chat & Conversations (`/chat`)

### 6.1 GET `/chat/conversations`
* **Description:** Retrieve the list of active chat groups for the current user.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  [
    {
      "id": "conv_999-...",
      "listing": {
        "id": "laptop_123-...",
        "title": "MacBook Air M2 2023",
        "price": 82000.0
      },
      "other_participant": {
        "id": "a6b18c0d-...",
        "name": "John Doe",
        "avatar_url": "..."
      },
      "last_message": {
        "content": "Can we meet today?",
        "created_at": "2026-07-18T09:00:00Z",
        "sender_id": "a6b18c0d-..."
      },
      "unread_count": 1,
      "is_muted": false
    }
  ]
  ```

### 6.2 GET `/chat/conversations/unread-count`
* **Description:** Total unread chat count for the badge icon on app navigation tabs.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "unread_count": 3
  }
  ```

### 6.3 POST `/chat/conversations`
* **Description:** Initialize a conversation about a specific item.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "listing_id": "laptop_123-...",
    "initial_message": "Hey John, interested in the MacBook!"
  }
  ```
* **Response (201 Created):**
  ```json
  {
    "message": "Conversation started.",
    "conversation_id": "conv_999-...",
    "message_id": "msg_001-..."
  }
  ```

### 6.4 GET `/chat/conversations/{conversation_id}`
* **Description:** Paginated chat history inside a conversation.
* **Auth Required:** ✅ Access Token required
* **Query Parameters:**
  * `page` (int, default: 1), `limit` (int, default: 20)
* **Response (200 OK):**
  ```json
  {
    "messages": [
      {
        "id": "msg_001-...",
        "sender_id": "buyer_id-...",
        "message_type": "text",
        "content": "Hey John, interested in the MacBook!",
        "created_at": "2026-07-18T08:50:00Z",
        "is_read": true
      }
    ],
    "total": 1
  }
  ```

### 6.5 DELETE `/chat/conversations/{conversation_id}`
* **Description:** Delete/archive conversation for the requester.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  {
    "message": "Conversation deleted."
  }
  ```

### 6.6 DELETE `/chat/messages/{message_id}`
* **Description:** Delete a specific message.
* **Auth Required:** ✅ Access Token required
* **Query Parameters:**
  * `delete_type` (string, required: `"me"` or `"everyone"`)
* **Response (200 OK):**
  ```json
  {
    "message": "Message deleted for everyone."
  }
  ```
  *(Note: If `delete_type = "everyone"`, the other user receives a WebSocket event notifying them to hide/remove the message bubble)*

### 6.7 POST `/chat/messages/delete-batch`
* **Description:** Batch delete multiple messages.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "message_ids": ["msg_001-...", "msg_002-..."],
    "delete_type": "me"
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "2 messages deleted."
  }
  ```

### 6.8 PATCH `/chat/conversations/{conversation_id}/mute`
* **Description:** Toggle push notifications on and off for this conversation.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "is_muted": true
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "message": "Conversation muted successfully."
  }
  ```

---

## 7. Notifications (`/notifications`)

### 7.1 GET `/notifications`
* **Description:** Fetch user's in-app activity notifications.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  [
    {
      "id": "notif_111-...",
      "title": "New Follower",
      "body": "Alice Smith started following you.",
      "type": "follow",
      "data": { "follower_id": "xyz-..." },
      "is_read": false,
      "created_at": "2026-07-18T12:00:00Z"
    }
  ]
  ```

### 7.2 PATCH `/notifications/{notification_id}/read`
* **Description:** Mark one notification as read.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  { "message": "Notification marked as read." }
  ```

### 7.3 PATCH `/notifications/read-all`
* **Description:** Mark all notifications as read.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  { "message": "All notifications marked as read." }
  ```

### 7.4 DELETE `/notifications/{notification_id}`
* **Description:** Dismiss notification.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  { "message": "Notification dismissed." }
  ```

### 7.5 DELETE `/notifications`
* **Description:** Clear notification history.
* **Auth Required:** ✅ Access Token required
* **Response (200 OK):**
  ```json
  { "message": "All notifications cleared." }
  ```

### 7.6 POST `/notifications/register-device`
* **Description:** Register mobile/web FCM device token for system-wide push notifications.
* **Auth Required:** ✅ Access Token required
* **Request Body (JSON):**
  ```json
  {
    "device_token": "fcm_token_string_here",
    "device_type": "android" 
  }
  ```
  *(Note: `device_type` is `"android"`, `"ios"`, or `"web"`)*
* **Response (200 OK):**
  ```json
  {
    "message": "Device token registered successfully."
  }
  ```

---

## 8. Search Utilities (`/search`)

### 8.1 GET `/search/suggestions`
* **Description:** Real-time search autocomplete suggestions.
* **Auth Required:** ❌ No
* **Query Parameters:**
  * `q` (string, required: prefix term, e.g., `"iph"`)
  * `limit` (int, default: 5)
* **Response (200 OK):**
  ```json
  {
    "suggestions": ["iphone", "iphone 15 pro", "iphone 13 charger"]
  }
  ```

### 8.2 GET `/search/trending`
* **Description:** Fetch trending keywords based on active listing search spikes.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "trending": ["macbook air", "royal enfield", "sofa set", "ps5"]
  }
  ```

---

## 9. Admin Panel (`/admin`)

> All admin routes require **admin role** verification (`get_admin` helper in deps.py).

### 9.1 GET `/admin/dashboard/stats`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):**
  ```json
  {
    "total_users": 15482,
    "total_listings": 42109,
    "active_listings": 28420,
    "pending_reports": 45,
    "daily_active_users": 2108
  }
  ```

### 9.2 GET `/admin/dashboard/activity`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):** Logs of recent platform activity events (registrations, reports, listings).

### 9.3 GET `/admin/dashboard/charts`
* **Auth Required:** 🔒 Admin
* **Query Parameters:** `range_days` (default: 30)
* **Response (200 OK):** Time-series data maps for rendering admin panel statistics charts.

### 9.4 GET `/admin/users`
* **Auth Required:** 🔒 Admin
* **Query Parameters:** `search_query`, `status`, `page`, `limit`
* **Response (200 OK):** Paginated details of matching users.

### 9.5 GET `/admin/users/{user_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):** Comprehensive profile with transaction, report, block, and listing history.

### 9.6 PATCH `/admin/users/{user_id}/status`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):**
  ```json
  {
    "status": "suspended",
    "reason": "Repeated report warnings regarding scam listings."
  }
  ```
* **Response (200 OK):**
  ```json
  { "message": "User status updated to suspended." }
  ```

### 9.7 DELETE `/admin/users/{user_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):**
  ```json
  { "message": "User account and all associated listings permanently deleted." }
  ```

### 9.8 GET `/admin/listings`
* **Auth Required:** 🔒 Admin
* **Query Parameters:** `category_id`, `status` (`"pending"`, `"active"`, `"reported"`), `page`, `limit`
* **Response (200 OK):** Paginated listings review queue.

### 9.9 GET `/admin/listings/{listing_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):** Complete details of a listing, including flags/moderation comments.

### 9.10 PATCH `/admin/listings/{listing_id}/status`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):**
  ```json
  {
    "status": "rejected",
    "moderator_notes": "Duplicate post of listing ID 9821."
  }
  ```
* **Response (200 OK):**
  ```json
  { "message": "Listing status updated." }
  ```

### 9.11 DELETE `/admin/listings/{listing_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):**
  ```json
  { "message": "Listing permanently deleted." }
  ```

### 9.12 GET `/admin/reports`
* **Auth Required:** 🔒 Admin
* **Query Parameters:** `type` (`"user"` or `"listing"`), `status` (`"pending"`, `"resolved"`), `page`, `limit`
* **Response (200 OK):** Paginated moderation ticket list.

### 9.13 GET `/admin/reports/{report_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):** Full report detail showing reporter, reported entity, and history.

### 9.14 PATCH `/admin/reports/{report_id}`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):**
  ```json
  {
    "action": "dismissed", 
    "notes": "Insufficient evidence provided."
  }
  ```
  *(Note: `action` is `"dismissed"` or `"action_taken"`)*
* **Response (200 OK):**
  ```json
  { "message": "Report ticket resolved." }
  ```

### 9.15 POST `/admin/categories`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):**
  ```json
  {
    "name": "Books & Hobbies",
    "icon_slug": "book-open",
    "order_index": 5
  }
  ```
* **Response (201 Created):**
  ```json
  { "message": "Category created.", "category_id": 8 }
  ```

### 9.16 PUT `/admin/categories/{category_id}`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):** Same fields as POST.
* **Response (200 OK):** Updated category schema.

### 9.17 DELETE `/admin/categories/{category_id}`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):**
  ```json
  { "message": "Category deleted. Associated items set to default category." }
  ```

### 9.18 POST `/admin/announcements`
* **Description:** Send a push notification to all users on the platform.
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):**
  ```json
  {
    "title": "Scheduled Maintenance",
    "body": "DealNest will undergo brief maintenance tomorrow at 02:00 AM IST."
  }
  ```
* **Response (201 Created):**
  ```json
  { "message": "Announcement broadcast sent.", "announcement_id": "ann_777-..." }
  ```

### 9.19 GET `/admin/announcements`
* **Auth Required:** 🔒 Admin
* **Response (200 OK):** List of past broadcasts.

### 9.20 PUT `/admin/announcements/{announcement_id}`
* **Auth Required:** 🔒 Admin
* **Request Body (JSON):** Same fields as POST.
* **Response (200 OK):** Updated announcement.

### 9.21 DELETE `/admin/announcements/{announcement_id}`
* **Description:** Retract an announcement and remove it from users' in-app feeds.
* **Auth Required:** 🔒 Admin
* **Response (200 OK):**
  ```json
  { "message": "Announcement retracted successfully." }
  ```

---

## 10. System & Health

### 10.1 GET `/health`
* **Description:** Check overall server, database, and cache connection health.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "status": "healthy",
    "database": "connected",
    "redis": "connected",
    "timestamp": "2026-07-18T13:20:00Z"
  }
  ```
* **Response (503 Service Unavailable):**
  ```json
  {
    "status": "unhealthy",
    "database": "disconnected",
    "redis": "connected"
  }
  ```

### 10.2 GET `/version`
* **Description:** Get deployed version for debugging/CI-CD audits.
* **Auth Required:** ❌ No
* **Response (200 OK):**
  ```json
  {
    "version": "1.0.0",
    "git_commit": "ae34f81",
    "environment": "production"
  }
  ```
