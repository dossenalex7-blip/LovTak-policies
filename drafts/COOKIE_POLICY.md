# LovTak Cookie and Local Storage Policy

**DRAFT — PENDING OWNER AND LEGAL REVIEW. NOT APPROVED.** Effective date: [DATE]

## 1. Scope
This draft concerns cookies, browser storage and comparable native application storage. The operator and contact are [LEGAL ENTITY] and [PRIVACY CONTACT].

## 2. Essential storage
The reviewed client configures Supabase Auth to persist sessions using AsyncStorage, with automatic token refresh and PKCE. On web, verify the underlying storage implementation and complete an actual cookie and browser-storage inventory before publication. Essential storage supports account access and security.

## 3. Preferences
Studio light/dark mode is stored under lovtak.studio.theme.v1 in browser localStorage or native AsyncStorage. Verify other preferences and chat drafts, their lifetimes and deletion behavior.

## 4. Analytics, advertising and third parties
Creator analytics and post-view tracking exist in source; these do not by themselves establish that analytics or advertising cookies are used. Inventory actual production requests, cookies, SDKs, embedded media, payment and identity providers. [CONFIRM PURPOSES, PROVIDERS AND RETENTION.]

## 5. Choices
Browser settings can restrict or clear browser storage, which may sign users out or reset preferences. Native storage controls differ. Do not promise an in-app consent manager or opt-out until implemented and tested. [CONFIRM CONSENT AND WITHDRAWAL MECHANISMS AND JURISDICTIONS.]

## 6. Updates and contact
[CONFIRM NOTICE PROCESS, EFFECTIVE DATE AND MONITORED CONTACT.]
