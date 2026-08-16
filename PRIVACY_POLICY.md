# Privacy & Data Protection Policy — Social Sentry

**Effective Date:** July 2026  
**Last Updated:** August 2026  
**App Name:** Social Sentry — Focus & Block (`com.socialsentry.ai`)  
**Developer Contact:** [mkshaon2024@gmail.com](mailto:mkshaon2024@gmail.com)  

At **Social Sentry**, your privacy is our highest priority. We are committed to transparency regarding how we handle, store, and protect your data. You can use Social Sentry's core focus features, reels blocker, study timers, and app blockers completely offline without creating an account or transmitting personal data.

---

### 1. On-Device Core Features (100% Private & Local)

You do **NOT** need an account to use Social Sentry's core focus and blocking tools. The following features run **100% locally on your device**:

- **Social Media Reels & Shorts Blocker**
- **App, Website, and Adult Content (NSFW) Blocker**
- **Force Mode, Safety Mode, and Scroll Limiter**
- **Local App Usage Statistics, Todo List, and Focus Timers**
- **AI Coach Chat History (Stored locally in on-device database)**

> **Permissions Notice:**  
> - **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`) & Usage Stats (`PACKAGE_USAGE_STATS`):** Used exclusively in real-time on your device to identify active distraction apps, block adult keywords/domains, and display overlay screens. **No browsing history, keystrokes, personal chats, or app usage telemetry is ever collected, transmitted, or stored on our servers.**
> - **Advertising ID (`AD_ID`):** Completely disabled and removed. Social Sentry does not track you across apps.

---

### 2. Optional Online Features & Data Collected

If you optionally choose to create an account, subscribe to Pro, or participate in community features, we collect only the minimal data required for those specific services:

| Feature | Data Collected | Purpose | Storage & Security |
|---|---|---|---|
| **Account Creation** *(Optional)* | Name, Email Address, Phone Number *(Optional)* | Account management and secure authentication via Supabase. | Encrypted at rest and in transit (TLS/HTTPS) in Supabase. |
| **Pro Subscription** | Obfuscated Account ID, Google Play Purchase Tokens | Verifying, activating, and restoring Pro access. | Google Play Billing & Supabase. |
| **Community Leaderboard** *(Optional)* | Display Name, Avatar, Study Time, Aura XP Score, Streak Days | Displaying public rankings and community progress. | Supabase Database. |
| **Community Map** *(Optional)* | Approximate Location (Jittered Coordinates) | Finding nearby study partners / seeing district-level productivity (only when explicitly enabled by user). | Temporary session storage in Supabase. |
| **Problem Reporting & Feedback** *(Optional)* | Text Description, Device Model/OS/RAM Specs, Optional Screenshot, Optional Voice Note (`RECORD_AUDIO`) | Investigating user-reported technical issues and fixing device-specific bugs. Audio permission is requested only if you choose to record a voice note. | Supabase Storage & Database. |
| **Referral & Affiliate Program** *(Optional)* | Referral Codes, Salted Device Hash, Payout Account Info *(For Affiliates)* | Crediting successful referrals, bot/fraud prevention (using salted hash, never raw device ID), and processing affiliate payouts. | Supabase Database. |
| **Crash Reporting & Diagnostics** | Anonymized Stack Traces, Device Hardware/OS Specs | Diagnosing crashes and improving app stability via Firebase Crashlytics. | Google Firebase Servers. |
| **Push Notifications** | Firebase Cloud Messaging (FCM) Device Tokens | Sending study reminders and friend notifications. | Firebase Cloud Messaging. |

---

### 3. Data Retention Policy

In compliance with Google Play Developer Policies, we disclose our exact data retention periods:

| Data Category | Retention Period | Post-Retention / Deletion Action |
|---|---|---|
| **Local Device Data (Rules, Timers, Block Lists, AI Chat History)** | Stored on-device until the app is uninstalled or app data/cache is cleared in Android Settings. | Deleted immediately upon uninstall or local app data wipe. |
| **Account & Profile Data (Name, Email, Leaderboard XP)** | Retained for the lifetime of your active account so your profile and stats persist upon login. | Permanently deleted within **30 days** upon receiving an account deletion request. |
| **Community Map Location Data** | Ephemeral: Retained only while location sharing is active. | Immediately set to null / wiped when sharing is toggled OFF. |
| **Crash Reports & Diagnostics (Firebase Crashlytics)** | Retained for up to **90 days** (Firebase standard retention schedule). | Automatically purged by Google Firebase after 90 days. |
| **Bug Reports & Audio Notes** | Retained for up to **12 months** for bug verification and QA resolution. | Permanently deleted after resolution or upon user request. |
| **Referral & Financial Records** | Retained for **24 months** to prevent referral fraud, bot farming, and maintain payout ledger history. | Permanently archived/anonymized after 24 months or upon account deletion. |

---

### 4. Data Deletion & Account Deletion Policy

You have the full right to delete your account and all associated cloud data at any time:

- **In-App:** Navigate to **Menu → Profile Settings → Delete Account & Data**.
- **Direct Email Request:** Email us at [mkshaon2024@gmail.com](mailto:mkshaon2024@gmail.com) with the subject line *"Delete My Social Sentry Account & Data"*.
- **Processing SLA:** All personal profile records, login credentials, uploaded voice notes, screenshots, and leaderboard scores will be permanently purged from our active databases within **30 days**.
- **Local Data Deletion:** You can delete all locally stored app data at any moment by navigating to **Android Settings → Apps → Social Sentry → Storage → Clear Data**.

---

### 5. Third-Party Service Providers

We partner only with trusted service providers that adhere to industry-standard privacy and security practices:
- **Supabase:** Cloud database and authentication ([Supabase Privacy Policy](https://supabase.com/privacy))
- **Google Firebase (Crashlytics, FCM):** Anonymized crash diagnostics and push notifications ([Google Privacy Policy](https://policies.google.com/privacy))
- **Google Play Billing:** Secure in-app subscription processing ([Google Payments Privacy](https://payments.google.com/legaldocument?family=0.privacynotice))

---

### 6. Our Core Privacy Commitments

- 🚫 **No Selling or Renting Data:** We never sell, monetize, or broker your personal data to third parties.
- 🚫 **Zero Third-Party Advertising:** Social Sentry is 100% ad-free with no ad tracking networks.
- 🔐 **Encrypted Data in Transit & at Rest:** All communications with backend servers use HTTPS/TLS encryption.

---

### 7. Contact Us

If you have any questions, feedback, or requests regarding this Privacy Policy or your personal data, please contact:

- **Developer / Support Email:** [mkshaon2024@gmail.com](mailto:mkshaon2024@gmail.com)
- **App:** Social Sentry — Focus & Block
