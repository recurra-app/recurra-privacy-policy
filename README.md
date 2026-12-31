# Recurra — Privacy Policy

**Last updated: December 31, 2026**

## Overview

Recurra is a bill and subscription tracking app. You can use it without an account, and then the bills and subscriptions you enter are stored only on your device. If you choose to sign in, they are also stored in your account so they can sync between your devices and so we can alert you to price changes.

This policy covers the Recurra app and the Recurra website, which are operated by Joshua Cantero, doing business as Recurra ("Recurra", "we", "us").

Recurra never asks for your bank login, card number, or bank account details, and it does not connect to your bank.

## Data You Enter

This includes your bills and subscriptions (name, amount, billing period, category, next due date, notes, color, and icon), the names of the profiles you create, and, if you link a subscription to a service, which service and plan it is and your price alert choices for it.

- **If you are not signed in,** this data is stored only on your device. We cannot see it, apart from the limited usage information described under Analytics.
- **If you are signed in,** this data is also stored on our servers, as described under Sync.

## Signing In (Optional)

You can sign in with Apple or Google. We never see your Apple or Google password. When you sign in, we receive and store:

- **Sign in with Apple:** an identifier for your account, your email address (or a private relay address if you choose to hide your email), and your name if you share it. Apple only provides your name the first time you sign in.
- **Google Sign-In:** an identifier for your account and your basic Google profile: your name, email address, and profile picture link.

We use this information to create your account, keep you signed in, and show you which account you are using. Accounts are managed through Supabase, our hosting provider.

## Sync

When you sign in, all the bills, subscriptions, and profiles on your device are uploaded to your account, including any you added before signing in. While you stay signed in, changes sync automatically.

- Synced data is stored in a database hosted by Supabase in East US (North Virginia). It is sent over an encrypted connection.
- Access rules in the database limit each signed-in user to their own data. Your data is not end-to-end encrypted, which means we could technically access it to operate the service.
- When you delete a bill, subscription, or profile, it is removed from the app and marked as deleted on our servers so your other devices remove it too. That record stays on our servers until you delete your account, although we may remove old records sooner.
- Signing out stops syncing. It does not delete the data on your device or on our servers.

## Price Alerts

If you are signed in and link a subscription to a service's plan, our servers regularly compare the price you entered with the plan's listed price and alert you to differences and changes. For this we store:

- The service and plan each subscription is linked to, when you linked it, any future price you scheduled, and whether you turned its alerts off
- Your alerts: the service and plan, your price and the listed price, the dates, and what you chose to do about each one
- Your notification setting and, on the free plan, which service your alerts cover
- Whether you have Recurra Pro and when it expires, which we check with RevenueCat

**Notifications are optional.** If you allow them, we also store a push token, which is an identifier that lets us send notifications to your device, along with your time zone, so they arrive during the day, and when the device last registered. A notification can include the name of a service, its listed price, and the price you entered. We send it through Expo, which passes it to Apple (or Google on Android) to deliver to your device.

You can turn alerts off for a subscription in its details. You can turn notifications off in Recurra's settings or in your device's settings. Signing out removes that device's push token from your account.

## Purchases

Recurra Pro is sold through Apple's App Store (or Google Play on Android), which handles payment. We never see your payment card details.

We use RevenueCat to check whether you have an active Recurra Pro subscription. RevenueCat processes your Recurra purchase history, basic device and app information, and an app user ID. If you are not signed in, that ID is random. If you are signed in, it is your Recurra account ID, so that Pro follows your account.

## Analytics

We use PostHog to understand how the app is used and to improve it. We collect:

- Actions in the app, such as opening it, adding, editing, or deleting an entry, viewing the Pro screen, starting or completing a purchase, signing in or out, and deleting an account
- Limited details about those actions: whether an entry is a bill or a subscription, its category and billing period, how many entries and profiles you have, whether you have Pro, the plan, price, and currency when you start a purchase, and error messages when a sign-in or purchase fails
- The screens you view
- The name of a service you pick from our list of popular services (for example, a streaming service)
- The name of the service, and in some cases the plan, when you link a subscription, see or act on a price alert, change a subscription's alert settings, or open a service's cancellation page. This includes subscriptions you typed in yourself and then linked
- Device and app information: device model, operating system, app version, screen size, language, and time zone
- Your IP address, which is sent with any internet request and may be used to estimate your general location, such as city or country

We do not send PostHog your name, your email address, the amounts you enter, your due dates, your notes, your profile names, what you type in search, or the names of entries you type in yourself. We do not record your screen.

If you are not signed in, analytics use a random ID. **If you sign in, analytics are linked to your Recurra account ID,** including earlier activity from the same device. Signing out starts a new random ID.

## Our Website

If you join the email list on our website, our website host, Netlify, stores your email address for us. We use it only to tell you about Recurra. You can ask us to remove it at any time by emailing recurra.app@gmail.com.

## Deleting Your Data

**Delete your account:** in the app, go to Settings > Account > Delete Account. This permanently deletes your Recurra account, including the name and email address stored with it, all the bills, subscriptions, and profiles synced to it, and your price alerts, notification settings, and push tokens. It cannot be undone. If you signed in with Apple, you will be asked to confirm with Apple first. We also ask Apple or Google to remove Recurra's access to your account, and ask RevenueCat and PostHog to delete the purchase records and analytics linked to it.

Deleting your account does **not**:

- **Remove data on your device.** Delete the app to remove it.
- **Cancel Recurra Pro.** Cancel it in your App Store (or Google Play) subscription settings.

You can also ask us to delete your analytics and purchase records without deleting your account, by emailing recurra.app@gmail.com.

**Without an account:** deleting the app removes the bills, subscriptions, and profiles stored on your device.

## How Long We Keep Data

- **Account and synced data:** until you delete your account, when it is deleted from our servers right away. Deleted data is removed from our hosting provider's backups within 30 days.
- **Price alerts, notification settings, and saved Pro status:** until you delete your account.
- **Push tokens:** until you sign out on that device or delete your account. We keep the 10 most recent devices per account. Delivery records for each notification are deleted after we check whether it arrived, usually within a few hours.
- **Website email list:** until you ask us to remove your address.
- **Analytics (PostHog):** up to 12 months. Analytics linked to your account are deleted sooner if you delete your account or ask us to delete them.
- **Purchase records (RevenueCat):** while your account exists. They are deleted within 30 days of you deleting your account or asking us to delete them. Copies in RevenueCat's backups are removed on RevenueCat's own schedule, generally within 90 days after that. Apple and Google keep their own records of purchases made through their stores, which we cannot delete.

## Data We Do Not Collect

- Bank logins, bank account numbers, or payment card details
- Precise location
- Advertising identifiers
- Contacts or photos

## Third-Party Services

These companies process data for us as described above:

- **Supabase** (accounts, sync, and hosting): https://supabase.com/privacy
- **RevenueCat** (subscription status): https://www.revenuecat.com/privacy
- **Expo** (sending notifications): https://expo.dev/privacy
- **PostHog** (analytics, hosted in the United States): https://posthog.com/privacy
- **Netlify** (website and email list): https://www.netlify.com/privacy/

Apple and Google provide sign-in, process purchases, and deliver notifications under their own privacy policies:

- **Apple:** https://www.apple.com/legal/privacy/
- **Google:** https://policies.google.com/privacy

## Data Sharing

We do not sell your data, and we do not share it with third parties for advertising or marketing. We share it only with the companies listed above so they can run the features described in this policy, or if the law requires it.

## Children's Privacy

Recurra is not directed at children under the age of 13 and we do not knowingly collect any information from children.

## Changes to This Policy

We may update this policy from time to time. Any changes will be reflected on this page with an updated revision date.

## Contact

If you have questions about this privacy policy, or want to access, correct, or delete your data, please contact us at recurra.app@gmail.com.

