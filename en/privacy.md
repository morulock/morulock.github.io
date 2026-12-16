---
title: Privacy Policy
---

# Morulock Privacy Policy

Effective date: December 23, 2026

Morulabs ("we", "us") handles the personal information of people who use the Morulock app and desktop browser extension (the "extension"; together, the "app") in accordance with the Personal Information Protection Act of the Republic of Korea. This policy explains what we handle and why, when we delete it, and who processes it for us.

This is a translation of the [Korean original](/privacy.html).

## 1. The short version

- **We can't see what's in your vault.** Passwords, license keys, notes, attachments, and everything else in your vault are encrypted on your device with your master password. Your master password, your recovery key, and the keys that open your vault never leave your device.
- To sync your devices, we store **a separately encrypted record of each item in your vault** on our server. We can't open these records. We can only see how many items there are, when each one changed, its approximate size, and how many devices you use.
- If you use **shared vaults**, the items in them are also encrypted on your device before they reach the server. We can't open them, but we can see who shares a vault with whom.
- **Paid subscriptions** (Plus and Family) are paid through the App Store or Google Play. We don't receive your card number or any other payment method. We only receive the status of your subscription.
- The only other personal information we handle is your **Morulock account information**. You create an account by signing in with Google or Apple, and you need an account to use the app.

## 2. What we handle and why

| Information | Where it comes from | Why |
|---|---|---|
| Email address | Google or Apple sign-in | To identify your account, show it on the account screen, and answer your questions |
| Sign-in method (Google or Apple) and the user identifier from that service | Google or Apple sign-in | To confirm you're the same person |
| When you signed up and when you last signed in | Created automatically | To manage accounts and clean up unused ones (section 3) |
| IP address and access records when you sign in or use the real-time connection | Created automatically (server logs) | To prevent abuse and respond to outages. While the app is open, the real-time connection lets it receive changes from your other devices right away. Vault contents don't pass through it |
| Encrypted records of vault items and encrypted attachments, their number, size, and time of change, and which device made the change (device identifier) | The app (sync) | To sync your devices, open your vault on a new device, and apply your plan's storage limit. We can't open the contents |
| (If you subscribe) The store you subscribed through (App Store or Google Play), product, plan, status (active, in a payment grace period, or expired), expiry time, whether it renews automatically, and the subscription identifier and status records from the store | App Store or Google Play | To confirm your plan, provide subscription features, and restore subscriptions |
| Account token sent to the store (a randomly generated value) | Created automatically | To link a store purchase to your account without sending the store your email address or user ID |
| (If you use shared vaults) Public keys used for sharing, who owns and belongs to each shared vault, the record of ownership transfers, and invite records (when an invite was created, accepted, and confirmed, and a hash of its verification value) | The app | To create shared vaults, invite people, and let them join, and to verify members' keys. Vault names and items are encrypted, so we can't see them |
| (If you use shared vaults) Encrypted records of the items in a shared vault, and who wrote each record | The app (sync) | To sync between members. Items shared by someone who has left remain as encrypted deletion markers. While you share an item, an encrypted copy is also kept in your own vault so it can be returned to you when sharing ends |

- We don't receive your name, photo, phone number, contacts, payment methods such as card numbers, or the email address of your store account.
- If you choose "Hide My Email" when you sign in with Apple, we receive the relay address that Apple creates.
- Other members of a shared vault see your email address with part of it hidden, such as `bo***@example.com`. Nicknames you give other people are shared only between your own devices and aren't sent to them. If you set "My name" in the shared vault settings, members of your shared vaults see that name. It's encrypted, so we can't see it.
- Each item in a shared vault shows members who added it. This is encrypted, so we can't see it.
- If you subscribe to **Family**, you (the owner) can see the partly hidden email addresses of the members who get Family benefits and the status of those benefits (receiving benefits, no spot left, or has their own subscription). Members can see whose Family they get their benefits from.
- We don't use advertising, analytics, or crash reporting tools.

## 3. How long we keep it

- We keep your account information, encrypted vault records, and subscription information **until you delete your account**, and delete them right away when you do. Payment records kept by the stores are covered by each store's policy.
- **Accounts without a vault** (no vault of their own and no shared vault they've joined) are deleted automatically once 30 days have passed since both sign-up and the last sign-in. We don't delete an account that has a subscription that hasn't ended.
- Items you delete are also deleted from the server after the deletion has reached all your devices (at least 30 days). The record that an item was deleted is removed 30 days after that.
- Signing out removes the vault from that device only. Your encrypted vault records stay on the server so you can sign in and open them again.
- Shared vaults: When the owner deletes a shared vault, all of its records are deleted. When a member leaves, the items they shared remain as deletion markers, which are removed in the same way as deleted items once they have reached all devices. Other records the member wrote before leaving stay as the other members' items. If you delete your account, the shared vaults you created are deleted with it unless you've transferred them to someone else.
- Invite records are kept as long as the shared vault exists and are deleted with it.
- Server logs and backups are kept for up to 7 days and then deleted automatically.
- Deleted information can't be recovered.

## 4. Processors and transfers outside Korea

The company below runs our account server for us, so personal information is transferred outside Korea, to Japan.

| | Details |
|---|---|
| Recipient | Supabase Pte. Ltd. (Singapore) · Contact: privacy@supabase.com |
| Country | Japan (a server in Tokyo) |
| Information transferred | Everything in section 2 |
| When and how | When you sign up, sign in, or sync, over an encrypted connection (HTTPS) |
| Purpose | Running the account server (sign-in, account checks, account deletion), storing encrypted vault records (sync), and recording subscription status |
| How long it's kept | As described in section 3 |

Information on the server is stored in Japan. Supabase's US affiliate (Supabase, Inc.) may access it when needed for technical support or operations. Even then, your vault contents are encrypted and can't be opened.

To verify subscriptions, our server exchanges subscription information with the companies below. We don't send them your name or email address.

| | Details |
|---|---|
| Recipient | Apple Inc. (United States, if you subscribed through the App Store) or Google LLC (United States, if you subscribed through Google Play) |
| Information exchanged | Subscription identifier, the account token described in section 2, and subscription status |
| When and how | When you subscribe or restore a subscription, and when the store notifies us of a change. Over an encrypted connection (HTTPS) |
| Purpose | To confirm that a payment was made and check the subscription status |

If you don't want your personal information to be transferred outside Korea, you can choose not to sign up. The app needs an account, so you won't be able to use it in that case.

## 5. Sharing with third parties

We don't provide personal information to third parties, except when the law requires it.

Items you put in a shared vault are opened by the members you chose, on their own devices. This is your choice, and we can't see the contents. Members may remember or write down passwords they've already seen, so we recommend changing shared passwords after you remove someone.

## 6. Other information the app exchanges

We don't receive the information below, but the app exchanges it with other services while you use it, so we want you to know about it.

- **Google and Apple sign-in**: When you sign in, the app communicates directly with Google or Apple. Their privacy policies apply.
- **Payments**: Subscription payments are handled by the App Store or Google Play, and their privacy policies apply.
- **Breach check** (a Plus feature you can turn off in Settings): The app doesn't send your passwords. It sends only the first 5 characters of a password's hash (SHA-1) to the Have I Been Pwned service. Your password can't be worked out from this value.
- **Exchange rates** (the Plus subscriptions screen): If you have a subscription priced in a currency other than Korean won, the app downloads the European Central Bank's public reference rates once a day. It sends nothing, and it always downloads the full table so that the currencies you use aren't revealed.
- **Checking apps that use passkeys** (Android): When you create or use a passkey in an app other than a browser, Morulock downloads a public file (`assetlinks.json`) directly from the site to check that the app really belongs to it. The site can see the IP address and time of this request. No vault contents or account information are sent.
- **Site icons** (only if you turn them on in Settings): This device connects directly to the sites of your saved accounts, and to the addresses where those sites keep their icons, to download the icons. The sites can see your IP address and the time of the request, and the network you're using can see which sites were contacted. Your usernames, passwords, and account information aren't sent, and we can't see these connections.
- **Text and barcode recognition**: License keys, serial numbers, and barcodes you read with the camera are recognized only on your device. Photos aren't sent to a server.
- **Notifications**: Reminders about warranties ending and subscriptions renewing are scheduled on your device.

### Desktop browser extension (Chrome and Edge)

The extension reads the vault you created on your phone in your desktop browser and fills the account you pick into sign-in fields. When you first open it, it tells you what's described below and asks for your consent. **It doesn't look at any web page until you agree.**

- **Web pages**: The extension looks for sign-in fields on the pages you open, inside your browser. It doesn't store page contents, what you type, or your browsing history, and it doesn't send them to us or anyone else. The address of the current tab is used only to find your accounts for that site and to make sure nothing is filled on a different site.
- **Filling**: Only the username, password, and verification code of the account you pick are entered in the fields on that page. The site receives what was entered.
- **What's stored in this browser**: Encrypted vault records, your email address, sign-in method, user identifier, and settings. Your master password isn't stored. The key that opens your vault stays only in browser memory while the vault is open and is removed when the vault locks or the browser closes. Signing out or removing the extension deletes everything it stored.
- **Clipboard**: To clear a copied password after 30 seconds, the extension checks at that moment whether the same value is still on the clipboard. Clipboard contents aren't stored or sent.
- The extension communicates only with Google or Apple when you sign in, and with the account server described in section 4.
- The extension's use of user information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. It's used only to provide the features described above, and it's never sold or used for advertising.

## 7. Your rights

You can ask to see, correct, or delete your personal information, or ask us to stop processing it, at any time.

- **See your account information**: In the app, go to Settings → Account to see your email address, sign-in method, and plan.
- **Delete your account**: In the app, go to Settings → Account → Delete account. Your account information on the server and the vault on this device are deleted. If you signed up with Apple, the connection to Apple sign-in is also removed. Deleting your account doesn't cancel a store subscription, so cancel it first in the store's subscription settings.
- **Ask for deletion without the app**: If you can't use the app, write to morulock.support@gmail.com and include the email address you signed up with. We'll delete the account without delay after confirming it's yours. See [Delete your account](delete-account.html) for details.
- To change your email address, change it in your Google or Apple account and sign in again.

## 8. How we protect your information

- Your vault is encrypted on your device, and we don't have the keys that open it.
- All communication is encrypted (HTTPS).
- Access rules on the server let only you read your account information. Administrator keys and the keys used to connect to the stores are kept only on the server.
- The app keeps your sign-in session inside the encrypted vault on your device. The extension also encrypts its session before storing it.

## 9. Cookies and tracking

The app, the extension, and this website don't use cookies or any other tracking technology.

## 10. Children under 14

Children under 14 can't sign up.

## 11. Privacy contact

| | Details |
|---|---|
| Person responsible for privacy | Morulabs privacy team |
| Contact | morulock.support@gmail.com |

You can also report a privacy violation or get advice from these organizations in Korea.

- Personal Information Infringement Report Center: privacy.kisa.or.kr / 118 (in Korea)
- Personal Information Dispute Mediation Committee: www.kopico.go.kr / 1833-6972 (in Korea)

## 12. Changes to this policy

If we change this policy, we'll announce it on this page and in the app 7 days before it takes effect. We'll announce changes that are unfavorable to you 30 days before.
