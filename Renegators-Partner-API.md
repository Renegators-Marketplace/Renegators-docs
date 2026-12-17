# Renegators Partner API

Welcome to the Renegators Partner API. This Server-to-Server (B2B) integration allows your backend to securely verify, consume, and monitor digital assets (licenses, subscriptions, and items) purchased on Renegators.

** Zero-Trust Rule:** Never expose your API keys in a frontend client. All requests must originate from your secure server.

---

##  1. The "Fast Start" Integration Logic

Renegators does the heavy lifting for you. You do not need to calculate expiration dates, grace periods, or ban states. We provide the absolute source of truth via two master flags: `is_valid` and `already_in_use`.

Here is the exact logic you should implement on your backend:

```javascript
// 1. Send the user's Secret Code to the Renegators Live /verify endpoint
const renegatorsResponse = await verifyAsset(userInputCode);

// 2. Evaluate the Master Switch
if (!renegatorsResponse.data.is_valid) {
    //  STOP: The asset is expired, refunded, banned, or fake.
    return "Access Denied. Code is invalid or expired."; 
}

// 3. Handle First-Time vs. Returning Users
// Note: Renegators will return a 200 OK here, NOT an error. It is up to you to reject the double-spend based on this flag.
if (renegatorsResponse.data.already_in_use) {
    //  SECURITY: This code is valid, but was consumed in the past.
    // If your app binds codes to specific accounts, you must check your database here:
    // - If this is the original owner logging in -> Grant access.
    // - If this is a stranger (e.g., the code was leaked online) -> Deny access.
    return "This code has already been claimed."; 
} else {
    //  This is a brand new, untouched code! 
    // It is now permanently consumed. Bind it to this user's account in your database.
    return "Premium Unlocked! Access Granted.";
}
```

### See It In Action (cURL)
Create a Project, generate an Offer (it stays hidden by default), grab your Sandbox key, and fire this into your terminal:

```bash
curl -X POST https://api.renegators.com/api/partners/YOUR_PROJECT_UUID/test \
  -H "Authorization: Bearer rg_test_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"code": "YOUR_DASHBOARD_TFRES_TEST_CODE"}'
```

---

##  2. Identifiers & Use Cases

Renegators uses two different strings to identify an asset. It is critical to understand when to use which.

### The Secret Code (`code`)
**Format:** 29 Characters `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`
**Intent:** User UI Input & Claiming.
* This is the sensitive "license key" the user copies from Renegators and pastes into your application.
* **Validation:** Contains uppercase letters and numbers (excludes `0, 1, I, O` to prevent typos). You can validate the shape on your frontend before sending it to your backend:
  `const isValid = /^[A-Z2-9]{5}(-[A-Z2-9]{5}){4}$/.test(input);`

> ** UX Tip:** Run this regex validation on your frontend *before* calling our API. It prevents unnecessary network requests and allows you to instantly warn the user if they accidentally pasted a code containing a `0` or an `O`.

### The Public Reference (`ref`)
**Format:** 19 Characters `RG-XXXXXX-XXXXXXXX` (e.g., `RG-A1B2C3-D4E5F607`)
**Intent:** Internal DB Storage & Background Syncs.
* This is a safe, read-only ID. Store it in your database alongside the user's profile.
* **Why use it?** Run nightly CRON jobs against this `ref` instead of storing or re-sending their Secret Code.
* **Validation:** `const isValid = /^RG-[A-F0-9]{6}-[A-F0-9]{8}$/.test(input);`

---

## 3. How Subscriptions Work (`expires_at`)

If the user bought a subscription, the payload will include an `expires_at` timestamp and a `billing_status`.

You do **not** need to calculate time. Simply cache the `expires_at` date in your database and grant the user access until that exact moment.

* **When they auto-renew:** Renegators handles the payment. The next time you verify that user's `code` or `ref`, the `expires_at` date will automatically be pushed forward.
* **If they cancel:** `billing_status` changes to `"CANCELED"`, while `is_valid` remains `true` through their paid `expires_at` date (and during the standard 3-day billing grace period before transitioning to `"EXPIRED"`).

### Handling One-Time Items (Quantity/Access)
If the user purchased a one-time item (like a pack of coins or a capacity boost), check `data.offer.value` in the success payload. This tells your backend exactly how many items to grant. You can safely map this integer directly to your database update queries.

---

## 4. Authentication & Endpoints
Get your API keys and generated Test Codes from the **Developer API** tab in your Renegators Project Dashboard.
![Renegators Developer API Dashboard](https://cdn.renegators.com/screenshot_dev_api_tab.png)

* **Header:** `Authorization: Bearer <YOUR_API_KEY>`
* **Content-Type:** `application/json`

### The Endpoint Routing Logic
Renegators uses exactly **two** URL endpoints to handle four distinct integration use cases based on your JSON payload:

| Environment | URL Endpoint | Required JSON Key | Action Required | Result |
| :--- | :--- | :--- | :--- | :--- |
| **Sandbox (Test)** | `POST .../:project_uuid/test` | `"code"` only | None (Stateless) | Simulates states using mock keys. (Note: `ref` is not supported here). |
| **Live (Production)** | `POST .../:project_uuid/verify` | `"code"` | `action: "consume"` | **⭐ Happy Path:** Destructive. Permanently claims the user's asset. |
| **Live (Production)** | `POST .../:project_uuid/verify` | `"ref"` | `action: "verify"` *(Optional)* | **⭐ Happy Path:** Read-Only. Background CRON check via Public Ref. |
| **Live (Production)** | `POST .../:project_uuid/verify` | `"code"` | `action: "verify"` *(Optional)* | **Edge Case:** Read-Only. Checks if a secret code is valid *without* claiming it. |

### Option A: The Sandbox (Testing)

**Endpoint:** `POST https://api.renegators.com/api/partners/:project_uuid/test`

> **Prerequisite:** You must create at least one Listing (Offer) in your Project dashboard before the sandbox can generate test codes.

Use your `rg_test_...` key. This endpoint is entirely **stateless** and does not affect real database inventory. You can **only** pass a `code` here. Use the deterministic test codes generated in your dashboard:

| Test Code Prefix | Simulates | 
| ----- | ----- | 
| `TFRES-...` | A brand new, valid code | 
| `TUSED-...` | An already consumed, valid code | 
| `TEXPR-...` | A past-due subscription | 
| `TBLOC-...` | An asset disabled due to chargeback | 

### Option B: Live Production

**Endpoint:** `POST https://api.renegators.com/api/partners/:project_uuid/verify`

Use your `rg_live_...` key. This connects to real user inventory. 

**1. To Claim an Asset (⭐ Primary Integration / User UI):**
**This is the most common request you will make.** You will trigger this exactly when a user pastes their Secret Code into your application to unlock access. 

This action is destructive: it permanently locks the asset, stamps your activation time, and prevents anyone else from using the code. You **MUST** use the `code` here. Do not send a `ref` in this request.
```json
{
  "code": "XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
  "action": "consume"
}
```

**2. To Check Access internally (Read-Only / CRON jobs):**
Safely checks if an asset is valid or expired without altering its state. You MUST use the `ref`. Do not send a `code` in this request.
```json
{
  "ref": "RG-A1B2C3-D4E5F607"
}
```

>  **Important:** You can verify using a Public Ref, but you can **only** consume using a Secret Code.

---

##  5. The Success Payload

A successful lookup always returns **HTTP 200**. We include the `request_id` for debugging.

```json
{
  "status": "success",
  "livemode": true,
  "request_id": "019ce6cf-ea2f-7667-ba0a-c11684a6c670",
  "data": {
    "is_valid": true,
    "already_in_use": true,
    "project": {
      "id": "019cd415-0a7e-717b-a837-944995243add",
      "title": "My Awesome Game"
    },
    "offer": {
      "id": "019cd92d-5a69-764a-bda5-892f3b3714e6",
      "title": "Pro Tier Subscription",
      "billing_mode": "subscription",
      "type": "access",
      "value": 1
    },
    "asset": {
      "public_ref": "RG-2E33A1-BCFF4A09",
      "status": "CONSUMED",
      "billing_status": "ACTIVE",
      "expires_at": "2026-04-13T10:46:35.000Z",
      "partner_activated_at": "2026-03-13T10:48:31.549Z"
    },
    "custom_metadata": {
      "server_realm": "EU-West",
      "discord_role_id": "123456789"
    }
  }
}
```

| Field | Description | 
| ----- | ----- | 
| `is_valid` | **The Master Switch.** If `false`, deny access immediately. | 
| `already_in_use` | If `true`, someone already ran `action: "consume"` on this code. | 
| `billing_mode` | `"payment"` (one-time) or `"subscription"` | 
| `type` | `"access"`, `"quantity"`, or `"discount"` | 
| `billing_status` | `"ACTIVE"`, `"CANCELED"`, `"PAST_DUE"`, or `null` (for one-time `"payment"` offers) |
| `expires_at` | `null` for one-time payments; timestamp for subscriptions | 
| `partner_activated_at` | The exact UTC time this asset was first consumed | 
| `custom_metadata` | Custom JSON attached to the listing by the creator | 

---
### Asset Status Lifecycle (`status` enum)

The `data.asset.status` field will always return one of the following five states, representing the asset's current lifecycle stage:

| Status | Description |
|---|---|
| `"LOCKED"` | The asset is newly created and unconsumed. It is sitting safely in the vault and is ready to be claimed or transferred. |
| `"CONSUMED"` | The asset has been successfully redeemed. The cryptography is broken, and access is now permanently bound to the user. |
| `"TRANSFER_PENDING"` | The asset is currently in the middle of a handover. The system is waiting for the new owner to complete the checkout/billing swap. |
| `"BLOCKED"` | Access has been suspended. This typically occurs due to a Stripe chargeback, a fraud system flag, or a manual revoke by the founder. |
| `"EXPIRED"` | The redemption window has closed without being claimed, or the underlying subscription has fully lapsed. |
> **Live `/verify` Behavior:** `is_valid: true` is returned **only** when `status` is `"CONSUMED"` (meaning the buyer has revealed the key in their Vault). Requests for `"LOCKED"`, `"TRANSFER_PENDING"`, `"BLOCKED"`, or `"EXPIRED"` assets return HTTP `200` with `{ "is_valid": false, "already_in_use": false }` and `request_id`.

## 6. Concurrency, Errors & Limits

### Race Conditions & Idempotency

Our sys uses **atomic database locks**. If your server accidentally double-fires a `consume` request simultaneously (or a user clicks a button twice), only one will succeed. The second request will safely return `200 OK` with `already_in_use: true`.

> It is always safe to retry timed-out requests.

### Error Payload Shape

If a request fails validation, authentication, or hits a rate limit, the API will return standard HTTP error codes with a consistent JSON envelope.

> Always include the `request_id` if you contact Renegators Support.

```json
{
  "status": "error",
  "message": "Rate Limit Exceeded: Too many verification requests. Please slow down.",
  "request_id": "019ce6cf-ea14-716a-9559-8814df9e1f3b"
}
```

### HTTP Status Codes & Infrastructure Errors

Every response includes an `X-Request-Id` header matching `request_id` in the JSON body for support and debugging.

| Code | Reason | Resolution |
| :--- | :--- | :--- |
| **400** | Bad Request | Invalid payload (e.g., passing both `code` and `ref`, attempting `action: "consume"` with a Public Ref, or missing a required field). |
| **401** | Unauthorized | Missing/invalid Bearer token, malformed Project UUID, unknown key, or wrong environment key (`TEST` on `/verify` or `LIVE` on `/test`). |
| **403** | Forbidden | Your API key was revoked in the Renegators dashboard, or the project is restricted/suspended. |
| **404** | Not Found | Check your endpoint syntax and ensure your `project_uuid` in the URL is correct. |
| **429** | Too Many Requests | You have exceeded the per-key rate limit. Respect the `RateLimit-*` response headers and retry with exponential backoff. |
| **500** | Internal Server Error | An unexpected server or database error occurred on our side. Safe to retry. |
| **503** | Service Unavailable | Renegators is undergoing brief maintenance (usually under 3 minutes). Queue your request and retry safely. |


[more infos here for AI llms-full.txt](https://renegators.com/llms-full.txt)
