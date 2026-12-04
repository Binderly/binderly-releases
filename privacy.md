---
title: Binderly Privacy Policy
permalink: /privacy/
---

# Binderly Privacy Policy

**Last updated: December 4, 2026**

This policy explains which personal data Binderly processes, why, for how long, who receives it and what your rights are. It is provided under Articles 13 and 14 of Regulation (EU) 2016/679 (the "GDPR").

## In short

- **Without an account, Binderly does not collect personal data.** Your collection stays on your computer. The app goes online only to download public card data (catalogs, prices, images) and, in the version downloaded from our website, to check for updates.
- **A Binderly account is optional.** If you create one, we process your **email address**, some technical data and the preferences you choose to save.
- **Your collection is encrypted on your computer before it leaves it.** Collection, lists, binders, decks and saved searches reach our server as blocks encrypted with a key we do not have: **we cannot read them**.
- **Some things we can see**: your account email, device names, preferences (including your display name, if you write one), the size and date of the encrypted blocks. Our providers record IP addresses in their logs.
- **Anyone who opens one of your public links can read** the shared list: that is what it is for.
- **No advertising, no analytics, no telemetry, no automatic crash reporting, no cookies.**

## 1. Who the controller is

The controller is **Mattia Tomaselli**, an individual (not a company), Via Buratella 10C, 16133 Genova, Italy, trading under the name TomasDEV.

- Privacy and rights: **privacy@binderlyapp.com**
- Support: **support@binderlyapp.com**
- Reports of illegal content in public links: **support@binderlyapp.com**

We have not appointed a data protection officer, because our processing does not fall under the cases in which Article 37 GDPR makes it mandatory.

## 2. Using the app without an account

### 2.1 Data that stays on your computer

The app stores in your user profile's application data folder: the downloaded card catalog; your collection (copies with condition, language, finish, grading and, if you enter them, purchase price and date, manual value, location, tags, notes); multiple collections, lists, wishlists, checklists and target prices; binders; decks; saved searches; a daily snapshot of the estimated value; settings; automatic backups (the last 14 daily ones and up to 3 copies made before a "Replace"); the image cache.

**This data is not sent to us.** We cannot see it. The local database is not encrypted by the app: it is protected like the other files in your profile.

Files you create with export, manual backup, "Share as file", PDFs and labels stay where you save them. If you choose a synced folder (OneDrive, Dropbox…) for backups or for **folder sync**, the upload is done by that service under its own terms; with folder sync you can encrypt the files with a passphrase.

The interface remembers some settings in the window's local storage (`localStorage`); it uses no cookies.

### 2.2 Direct connections to third-party services

To work, the app contacts these services **directly from your computer**. Each receives your **IP address** and the technical details of the request (including the app's name and version, `Binderly/<version>`), **never your collection**. Each processes this data as an independent controller under its own privacy policy.

| Service | What is downloaded | When |
| --- | --- | --- |
| Scryfall (`api.scryfall.com`, `cards.scryfall.io`, `backs.scryfall.io`) | Magic cards, sets, prices, legalities, images | Catalog download and refresh, images shown |
| YGOPRODeck (`db.ygoprodeck.com`, `images.ygoprodeck.com`) | Yu-Gi-Oh! cards and images | Same |
| TCGdex (`api.tcgdex.net`, `assets.tcgdex.net`) and Scrydex (`images.scrydex.com`) | Pokémon cards, prices and images | Same; a Pokémon card's price is requested when you open its details, so TCGdex can tell which cards you look at |
| Lorcast (`api.lorcast.com`, `cards.lorcast.io`), LorcanaJSON (`lorcanajson.org`), Ravensburger (`api.lorcana.ravensburger.com`) | Disney Lorcana cards and images | Same |
| GitHub (`github.com`) | Latest version information and installers | Only in the version downloaded from our website: update check (at most once a day) and download. The Microsoft Store version updates only through the Store |
| European Central Bank (`www.ecb.europa.eu`) | The official euro/dollar reference rate (a small public file, the same for everyone) | At most every 6 hours while the app is open, to convert prices paid and values entered by hand when you have not entered your own rate |

On Windows the interface uses the Microsoft Edge WebView2 component; on macOS and Linux the system web view. Their maker's privacy statement applies to them.

## 3. Binderly account and Binderly Cloud

The account is optional. It lets you sign in without a password using an emailed code; keep your preferences on all your computers; and sync your data, keep cloud backups and create public links.

### 3.1 What we process

| Data | Why | Readable by us? |
| --- | --- | --- |
| **Email address**, account creation date, random identifier, date the account was last used and of any inactivity notice | Create and manage the account, send sign-in codes and security notices, answer support, apply the retention periods (section 9) | Yes |
| **Sign-in code** (6 digits) | Passwordless sign-in and email change | No: we keep only a fingerprint (with the email it was sent to) |
| **Devices**: device name, dates added and last used, fingerprint of the session token, revocation | Manage sessions and show you where you are signed in | The name, yes. **By default it is your computer's name** (e.g. as set in Windows), which sometimes contains your name: you can change it |
| **Account preferences**: theme, look, accent, language, text size, contrast, reduced motion, shortcuts and, **only if you write one**, a **display name** (up to 40 characters) | Same settings on every computer | **Yes**: they say nothing about your collection |
| **Wrapped data key** (encrypted with your 12-word recovery key and, if set, a passphrase) | Connect a new computer | No: we cannot open it |
| **Encrypted blocks** of collection, lists, binders, decks, saved searches and valuation settings | Sync between your computers | No. We see only size, date, originating device and identifier |
| **Cloud backups** (the last 3, up to 16 MiB each) | Restore your data | No. We see size, date and device |
| **Copy before a start-over**: the encrypted blocks, cloud backups and wrapped keys as they were before "Reset the group" or "Start over", and the wrapped keys replaced in the meantime | Put your previous data back if you ask, for example if someone used access to your email to start over | No: it is the same encrypted data as before |
| **Public links**: encrypted block of the shared list, type, size, date, optional expiry, **number of views** | Publish the list you chose to share | Content no (the key never reaches the server); technical data yes |
| **Plan and entitlements**: plan end date, entitlements assigned to the account (e.g. a special theme), who assigned them | Know which features you are entitled to | Yes |
| **Pairing appointments** between two of your computers | Connect a new computer securely | No: the answer is encrypted; lasts 10 minutes |
| **Anti-abuse counters** with a fingerprint of IP and email | Limit attempts and mass sending | No: fingerprints, at most one day |
| **Support requests** (from the app, the contact form on our website or by email): your email address, the name and subject if you give them, the topic, the messages exchanged, our replies and internal notes, and — only if you send them — technical details such as app version and system. Requests sent from the app while signed in, or from your account's email address, are linked to your account | Answer you and keep track of the conversation | Yes |
| **Account suspension**: date and internal reason, if we suspend an account for a breach of the terms (for example abusive public links). A suspended account cannot sync and its public links do not open, but you can still sign in, download and delete your data and write to us | Protect the service and other people | Yes |
| **Administrator action log** (e.g. plan granted, device removed, account viewed, suspended or deleted, support reply sent) | Account for what we do on accounts | Yes: account identifier, action, date, optional note. It does not keep the email of a deleted account |

**What we cannot do.** We cannot read your collection, lists, notes, prices or binders, and **we cannot recover them** if you lose all your connected computers **and** your recovery key. Someone who controls your mailbox can sign in to your *account* (and, for example, see preferences and devices or delete the account), but cannot read your collection without the recovery key or an already connected computer.

### 3.2 Emails we send

Service emails only: the sign-in code; a notice when a new device signs in to your account; a notice when your Binderly Cloud group is started over or restored; the code to confirm a new email address and a notice to the old address when it changes; a notice before an account unused for almost two years is deleted automatically (section 9). They are sent from `no-reply@binderlyapp.com`, replies go to `support@binderlyapp.com`. When you write to us we may also send a confirmation that your request arrived and, of course, our replies: these come from `support@binderlyapp.com` and carry the request code in the subject, so your answers end up in the same conversation. **No tracking pixels, no rewritten links.** No newsletters or advertising.

### 3.3 Legal bases

| Processing | Legal basis (Art. 6 GDPR) |
| --- | --- |
| Account, sign-in, devices, preferences, sync, cloud backups, public links, service emails | Performance of the contract you accept when creating the account (point b) |
| Anti-abuse counters, proof of work, new-device notices, technical logs, admin log | Legitimate interest in protecting the service and its users and in accounting for our actions (point f) |
| Copy before a start-over and its notice | Legitimate interest in protecting your data from a reset you did not want (point f) |
| Support | Contract or pre-contractual steps (point b) and legitimate interest in replying (point f) |
| Handling reports of illegal content | Legal obligation (point c: Regulation (EU) 2022/2065, Art. 16) and legitimate interest (point f) |

You can object at any time to processing based on legitimate interest (section 10).

## 4. Public links and the people who open them

With a public link (list, duplicates or collection) **anyone who has the link can read the list**, without an account. The key that opens it is in the part of the address after the `#` sign, which browsers do not send to our server: we keep only the encrypted block. **Do not share a link containing data you don't want others to see** (for example personal notes or purchase prices): anyone who receives it, even second-hand, can read it until you revoke it or it expires.

**If you open a public link someone sent you** (even if you don't use Binderly), our server receives your IP address and the technical details of the request (browser, time). We use them only to serve the page and to limit abuse (at most 600 views per hour per address, counted with a fingerprint of the IP that disappears within a day), plus what our provider's logs record (section 7). We count how many times the link was opened, **without knowing who opened it**: the link's creator sees only the number. The page uses no cookies, loads nothing from other sites, sends no referrer and asks search engines not to index it. Legal basis: our legitimate interest in serving the requested page and protecting it from abuse (Art. 6(1)(f)).

## 5. Cloud backup

The backup is compressed and encrypted on your computer with your data key. We keep the last 3: when a new one arrives, the oldest is deleted. You can list, download and delete them in the app. "Reset the group" and "Start over" remove them from your group, because the key changes; we keep a copy of the previous state for 30 days (section 9), so that support can put it back if you ask.

## 6. Payments

There are no payments at the moment: Binderly and Binderly Cloud are free of charge. If we introduce paid plans, we will update this policy **before** anything is sold and tell you what changes (for example, who processes the payment).

## 7. Who receives the data

We do not sell or rent your data and do not use it for advertising. We share it only with:

| Recipient | Role | What it receives | Where |
| --- | --- | --- | --- |
| **Cloudflare, Inc.** | Processor: server (Workers), database (D1, Western Europe), DNS, admin page protection (Access), logs | Everything on the server (mostly encrypted) and IPs in logs | US-based company; the code runs on Cloudflare's global network, so a request may be served outside the EU |
| **Zoho Corporation B.V.** | Processor: the mailbox of our addresses (support@, privacy@, security@) | The emails you send to those addresses and our replies | EU data centre |
| **Resend** | Processor: email delivery | Your email address and the message text (e.g. the code) | US-based company; it may process data outside the EU |
| **Authorities** | Independent controllers | Only what the law obliges us to provide | — |

## 8. Transfers outside the European Union

Cloudflare and Resend are based in the United States. Transfers to the United States rely on the **EU–U.S. Data Privacy Framework** (European Commission adequacy decision of 10 July 2023), under which Cloudflare and Resend are certified, and, for Cloudflare, also on the European Commission's **standard contractual clauses** included in its data processing agreement. You can ask us for a copy of the safeguards at privacy@binderlyapp.com.

## 9. How long we keep data

| Data | How long |
| --- | --- |
| Account (email, creation date, preferences, entitlements, wrapped key) | Until you delete the account. An account **not used for 24 months** is deleted automatically, after an email notice sent at least 30 days before |
| Sign-in code (fingerprint and email) | Valid 10 minutes; deleted about an hour after expiry |
| Device session | Expires 90 days after last use (renewed by use). An expired device is deleted 90 days after expiry (so at most about 180 days after last use); immediately if you delete the account |
| Encrypted sync blocks | Until you delete the account or reset the group |
| Cloud backups | The last 3; until you delete them or the account |
| Copy of the group before a start-over or reset, and wrapped keys replaced | 30 days, then deleted by the nightly cleanup; immediately if you delete the account |
| Public links | Until revoked, until the expiry you chose (one hour to one year) or account deletion; expired links are deleted nightly |
| Pairing appointments | Valid 10 minutes; deleted on pickup or by the nightly cleanup |
| Anti-abuse counters (IP and email fingerprints) | At most one day |
| Administrator action log | 24 months; records of an account being viewed, 12 months |
| Cloudflare technical logs (IP, requests, errors) | A few days, as set by Cloudflare for the plan in use |
| Resend delivery logs | A few days, as set by Resend for the plan in use |
| Database restore history (Cloudflare D1) | Up to 30 days (7 days on the free plan): deleted data may remain in this history until then, accessible only to us and used only to restore the service after a failure |
| Support requests (messages, replies, notes) and support emails | 24 months after the request is closed. A request waiting for your answer is closed automatically after 30 days. If you delete your account, your requests are no longer linked to it but are kept for the same period |
| Account suspension (date and reason) | Until the suspension is lifted or the account is deleted; the action stays in the administrator log (24 months) |
| Reports of illegal content | 12 months after closure, unless requested by authorities or needed for legal defence |

## 10. Your rights

You have the right to request **access** to your data, **rectification**, **erasure**, **restriction**, **portability**, and to **object** to processing based on legitimate interest (Articles 15-22 GDPR). We make no decisions based solely on automated processing that produce legal effects on you.

Many things you can do **directly in the app** (Settings → Binderly Cloud):

| What you want | Where |
| --- | --- |
| See and download your account data (JSON: account, devices, preferences, entitlements, list of blocks, backups and links) | "Download account data" |
| Change your email | "Change email" (code to the new address, notice to the old one) |
| Correct display name and preferences | App settings |
| Remove a device or sign out everywhere | Device list, "Sign out of all devices" |
| Revoke a public link | Public links list |
| Delete cloud backups | "Cloud backups" |
| **Delete the account and all server data** | "Delete the account" (data on your computers stays) |
| Get your collection in a portable format | CSV/JSON export in the app (it is already on your computer, readable by you) |

For anything else, write to **privacy@binderlyapp.com** from your account's email address. We reply within **one month** (extendable by two months for complex requests, with notice). We will ask you to confirm the request from the account email: that is how we identify you. Remember that **we cannot give you your collection in readable form**: it is encrypted and we don't have the key, but you already have it on your computers.

**Complaints.** You can lodge a complaint with the Italian *Garante per la protezione dei dati personali* (www.garanteprivacy.it) or with the supervisory authority of the EU country where you live or work.

## 11. Minimum age

To create an account you must be at least **16** years old. The app without an account can be used at any age, because it collects no data. If you believe a child under this age has created an account, write to us and we will delete it.

## 12. Security

Encryption of collection data on your computer (XChaCha20-Poly1305, 256-bit key; 12-word recovery key; optional passphrase processed with Argon2id on your computer); AES-256-GCM encryption of public links with the key in the address; passwordless sign-in with one-time codes, limited attempts and anti-abuse proof of work; expiring sessions; tokens and codes stored only as fingerprints; device secrets in the operating system keychain; admin page protected by Cloudflare Access with an action log. An external cryptographic review **has not been done yet**. No system is 100% secure: if we discover a breach affecting you, we will notify you as required by law.

## 13. Cookies and similar technologies

Neither the app, nor the website, nor the public link page set cookies or use tracking tools. The app uses the window's local storage only to remember your settings.

## 14. Changes to this policy

If we change how we process data, we update this policy **before** the change takes effect and change the date at the top. For important changes (for example a new provider receiving readable data or a new purpose) we also tell you by email or in the app, if you have an account.

## 15. Unofficial project

Binderly is an unofficial project, not affiliated with, endorsed or sponsored by the game publishers. See also our [terms](https://binderlyapp.com/terms), section 5.
