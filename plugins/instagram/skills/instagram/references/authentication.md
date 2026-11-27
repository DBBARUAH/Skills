# Instagram Authentication Guide

## Prerequisites

- Facebook Business App at developers.facebook.com
- Instagram Business or Creator account linked to a Facebook Page
- App products enabled: Instagram Graph API
- Page Publishing Authorization (PPA) completed if required by the connected Page

**Important:** If the connected Facebook Page requires PPA, publishing will be blocked until PPA is completed. Advise users to complete PPA preemptively since there's no API to check if it's required.

## Required Environment Variables

```
INSTAGRAM_ACCESS_TOKEN=<long-lived-token>
INSTAGRAM_BUSINESS_ACCOUNT_ID=<ig-account-id>
```

Store in `.env` at project root. Never commit or expose.

## Two Auth Paths

### Instagram API with Instagram Login (Business Login)
- Host: `graph.instagram.com`
- Permissions: `instagram_business_basic`, `instagram_business_content_publish`, `instagram_business_manage_insights`

### Instagram API with Facebook Login
- Host: `graph.facebook.com`
- Permissions: `instagram_basic`, `instagram_content_publish`, `pages_read_engagement`, `instagram_manage_insights`
- If user has a Business Manager role on the Page, also needs: `ads_management`, `ads_read`

## Getting Credentials (Instagram Login path, used by `scripts/ig_api.py`)

No Facebook Page is needed on this path.

1. Switch the Instagram account to **Professional** (Creator or Business) in the Instagram app.
2. At developers.facebook.com > My Apps > **Create App**, choose the use case
   **"Manage messaging & content on Instagram"** (type Business).
3. In the app: **Instagram > API setup with Instagram business login**.
   Under "Generate access tokens", **Add account**, log in to Instagram, and approve.
4. Click **Generate token** next to the account. Copy it: this is `INSTAGRAM_ACCESS_TOKEN`
   (long-lived, ~60 days).
5. Get the account ID:
   ```
   GET https://graph.instagram.com/v25.0/me?fields=user_id,username&access_token=<TOKEN>
   ```
   Use `user_id` as `INSTAGRAM_BUSINESS_ACCOUNT_ID`.
6. Verify: `python3 scripts/ig_api.py validate_token` and `get_profile`.

Refresh a long-lived token (valid and at least 24h old) before it expires:
```
GET https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=<TOKEN>
```

The app can stay in Development mode for your own account; Meta App Review is only needed
to access other people's accounts or Advanced Access features such as DMs.

## Permissions Reference

| Permission | Auth Path | Enables |
|-----------|-----------|---------|
| `instagram_business_basic` | Instagram Login | Profile, media, follower count |
| `instagram_business_content_publish` | Instagram Login | Upload/publish content |
| `instagram_business_manage_insights` | Instagram Login | Analytics access |
| `instagram_basic` | Facebook Login | Profile, media, follower count |
| `instagram_content_publish` | Facebook Login | Upload/publish content |
| `instagram_manage_insights` | Facebook Login | Analytics access |
| `pages_read_engagement` | Facebook Login | Page engagement data |
| `instagram_manage_messages` | Either (Advanced) | Read/send DMs |

**Advanced Access** requires Meta review (3-7 business days). Needed only for DM features.

## Token Expiration

- Short-lived: 1 hour
- Long-lived: ~60 days
- Validate with: `python3 scripts/ig_api.py validate_token`
- Refresh before expiration by exchanging again
