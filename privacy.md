# Privacy Policy

**Effective date: 28 December 2026**

This Privacy Policy explains how Pulse ("Pulse", "the app") handles your data.

The short version: **your financial data stays on your device and in your own iCloud, unless you choose to connect an AI assistant (section 6).** Pulse also measures which features are used and which errors happen, under a random ID that isn't tied to you, and you can switch this off in Settings. That measurement never includes amounts, balances, names or notes.

---

## 1. Who we are

Pulse is an independent iOS app. Contact: spruce.buffalo.6n@icloud.com.

## 2. Your financial data

You enter financial information into Pulse: accounts, transactions, budget categories, portfolio holdings, property values, scheduled entries, and similar. **This data is stored on your device, in Apple's SwiftData persistence layer.** It is not part of the usage measurement described in section 5. It leaves your device only through iCloud (section 3), through files you export, and, if you turn it on, through an AI assistant connection (section 6).

## 3. iCloud sync

If you have iCloud enabled on your device, Pulse uses Apple's CloudKit private database to sync your data between your own Apple devices (iPhone, iPad).

- **This sync stores your data in your private iCloud account, not on any server controlled by the developer.**
- The developer has **no access** to data in your private iCloud database.
- This sync is between you and Apple. See [Apple's Privacy Policy](https://www.apple.com/legal/privacy/) for how Apple handles iCloud data.
- You can disable iCloud sync at any time in iOS Settings → [your name at the top] → iCloud → Pulse.

## 4. Market prices

Pulse fetches live market data from **Yahoo Finance** to display current prices for the shares, ETFs, and cryptocurrencies in your portfolio, and current foreign-exchange rates for multi-currency display.

- These requests contain only the ticker symbol or currency pair being looked up (for example, "AAPL", "BTC-USD", "EUR/USD").
- These requests never contain your identity, account balances, transactions or holdings list.

Pulse contains no advertising network and no third-party SDK for measuring use or reporting crashes. The measurement in section 5 is Pulse's own, and nothing in it is used to follow you across other companies' apps or websites.

## 5. Usage measurement

Usage measurement is **on by default**. You can switch it off at any time in Settings → Privacy & security → Share usage data; Pulse then stops counting and sending.

### What is sent

The first time Pulse runs with measurement on, it creates a random ID on your device. The ID is not derived from your name, your Apple account, your device or anything else about you, and Pulse holds nothing that links it to you. A reinstalled app gets a new ID.

On each day you use the app, Pulse sends one summary for that day, and may replace it with an updated one later the same day. A summary holds exactly this:

- the random ID;
- the calendar day the summary is for, and the calendar day the ID was made;
- the app version and build number;
- the major iOS version (for example 18), the app's language (one of the ten Pulse ships in, or "other"), and whether the device is an iPhone or an iPad;
- roughly how many entries the app holds, as one of five ranges (none, under 100, under 1,000, under 10,000, or more);
- which main screens you opened and which actions you took that day (for example "added an expense", "ran an import", "created a backup"), each with a count that stops at "more than 20";
- which errors the app handled: the operation (for example bank sync, import, price refresh), the general kind (for example offline, timeout), whether a server answered with a 4xx or 5xx status, and a count;
- which first-run steps you have completed;
- which optional features are switched on (iCloud sync, app lock, hide numbers, hide cents, a widget, the watch app, a connected bank, notifications);
- which sections hold data (a budget period, holdings, scheduled entries, grants, properties).

### What is never sent

Amounts, balances, account or category names, notes, ticker symbols you hold, the text of an error, the time of day, or your location.

### Where it goes and how long it is kept

- Summaries are sent to a server run for Pulse on **Cloudflare** and stored in a database held **in the EU**.
- **A summary is deleted within 90 days.**
- Each night the server adds the summaries up into totals, such as how many installs were active or how many used a feature. The totals hold no ID and are kept longer.
- As a summary arrives, the server also records one count for each feature, each operation that had an error, and each first-run step in it. These count records hold no ID. Cloudflare keeps them for about three months. They are stored by Cloudflare outside the EU database described above.
- **No IP address is kept.** Like any internet service, Cloudflare sees the address a request comes from in order to carry it. Pulse's server does not read that address, does not store it, and has request logging switched off.

Usage data is not sold, not shared with advertisers, and not combined with anything else that could identify you.

### Switching off and erasing

- **Switch off:** Settings → Privacy & security → Share usage data. Pulse stops sending. What was sent before stays until you erase it or until it is deleted on the schedule above.
- **Erase:** Settings → Privacy & security → Erase my usage data. This deletes every summary stored under your ID from the live database at once, and from the database's restore history within 30 days. If measurement is still on, Pulse then starts again under a new ID.
- **What erasing cannot remove:** the totals and the count records described above. They hold no ID, so there is nothing to find yours by. The count records are gone after about three months.
- Deleting the app, or using "Delete all data" inside it, does not erase usage data. Erase it first if you want it gone sooner than the schedule above.

### Asking by email

Because nothing links the ID to you, we cannot look up your usage data from an email address, and **we will never ask you to send us your ID.** To erase your usage data, use the Erase button in the app. If you no longer have the app, your summaries are deleted within 90 days on their own.

## 6. AI assistants (only if you turn them on)

You can let an AI assistant answer questions about your Pulse figures: **Claude**, made by Anthropic, or **ChatGPT**, made by OpenAI. This is **off** until you allow it in Settings → Connections → AI assistants, and you allow each one separately. If you never do, nothing in this section happens.

### What is sent

While it is on, Pulse sends a copy of these figures to its server:

- net worth today, what it is made of, and its history;
- accounts: name, type, currency and balance;
- transactions: date, category, budget item, account, amount and currency;
- budget: planned, spent and left;
- holdings: name or ticker, quantity, value and gain;
- scheduled payments: date, category and amount.

The names are the ones you typed. Any run of four or more digits in a name is hidden before sending.

**Not sent:** notes, merchant names, account numbers, bank connection details, and your name or email.

Pulse replaces the copy when you leave the app and after a bank sync, if something changed.

### How it is kept

- The copy is locked with a key on your device before it is sent. **We keep your copy locked, and we don't keep the key.** The key is stored on your device and inside the sign-in to Pulse of each assistant you connect.
- **To answer a question, our server opens the copy for a moment**, in memory, with the key that the assistant sends along. It sends back the answer and keeps neither the key nor the opened copy.
- With the copy, the server keeps a random ID, a scrambled form of a secret that proves it is your device, the time and size of the last copy, and which assistants are connected and since when.
- With the first copy, your device sends a proof from Apple that it runs the real Pulse. The server checks it and doesn't keep it.
- The server runs on **Cloudflare**. The copy is stored and opened **in the EU**. Questions, answers and sign-in records may pass through or be cached by Cloudflare elsewhere.
- As with usage measurement, the server does not read or store IP addresses and keeps no request logs.

### Who gets the answers

The answers go to the company that runs the assistant you asked, under its own privacy policy:

- Claude: **Anthropic** ([privacy policy](https://www.anthropic.com/legal/privacy))
- ChatGPT: **OpenAI** ([privacy policy](https://openai.com/policies/privacy-policy/))

Both can only read. They cannot change anything in Pulse.

We don't sell these figures, use them for advertising, or use them for anything except answering your questions.

### Turning it off

- **Disconnect one assistant:** it loses access at its next question.
- **Turn off and delete the copy:** the copy is deleted from the server at once, and every assistant is disconnected. For 30 days Cloudflare can still restore the deleted copy, in its locked form. We can't switch that off.
- **If Pulse doesn't update the copy for 30 days**, for example because you deleted the app, it is erased on its own.
- "Delete all data" in Pulse also turns this off.
- **None of this deletes what an assistant has already told you.** Delete those chats in Claude or ChatGPT.

There is no account behind the copy, so we can't find yours from an email address. Use the buttons in the app.

## 7. Local authentication

If you enable Face ID, Touch ID, or device passcode lock in Pulse's settings, authentication is performed by Apple's `LocalAuthentication` framework on your device. **Biometric data never leaves your device** and is never accessible to Pulse or the developer.

## 8. Push notifications

Pulse uses Apple's Push Notification service to deliver reminders about upcoming vesting events for grants you have tracked. These notifications are scheduled on your device or via Apple's push service; the developer has no access to their content.

## 9. Data export and deletion

- **CSV export:** You can export your data to CSV files using Settings → Data → Export. These files are saved by you, locally; the developer never sees them.
- **Deleting your financial data:** uninstall the app from your device. If you have used iCloud sync, also delete the app's data from iCloud: iOS Settings → [your name at the top] → iCloud → Manage Account Storage → Pulse → Delete.
- **Deleting the copy an AI assistant reads:** see "Turning it off" in section 6. Uninstalling the app doesn't delete it at once; it is erased within 30 days.
- **Deleting usage data:** see "Switching off and erasing" in section 5.

## 10. Children's privacy

Pulse is rated 4+ in the App Store. It does not participate in Apple's "Made for Kids" program and is not directed at children under 13. Pulse does not ask for anyone's age. Usage measurement is described in section 5 and can be switched off in Settings.

## 11. International users

Your financial data stays on your device and, if you use it, in your own iCloud account, where Apple handles it under its own privacy practices and the data-residency rules of your iCloud account. If you connect an AI assistant, the copy described in section 6 is stored in the EU.

Usage summaries are stored in the EU. The count records described in section 5 are stored by Cloudflare and are not tied to the EU.

## 12. Changes to this policy

If this policy is updated, the "Effective date" above will change.

## 13. Contact

Questions about this policy or about Pulse's privacy practices: **spruce.buffalo.6n@icloud.com**.
