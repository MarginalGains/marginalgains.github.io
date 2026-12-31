# Winter Plays Pretend Privacy Policy

[日本語](./privacy-policy.md) / [简体中文](./privacy-policy.zh-Hans.md)

Marginal Gains, Inc. (“we”, “us”) sets out below how we handle your information in the game app “Winter Plays Pretend” (Japanese title “こぐまと偽物の冬”; the “App”) for smartphones and tablets. This Policy applies to the App in place of the general privacy policy that covers our other apps.

## Summary

- The App does not ask you to create an account. No screen asks for your name, address, email address or phone number.
- You decide whether to share play records and error reports with us. Choosing “Don’t share” leaves the game itself unchanged.
- Purchase checks, ad preparation and syncing between your devices run separately from that choice. Each is described below, together with how to stop it.

## Compliance with Laws

We comply with the Act on the Protection of Personal Information of Japan, other applicable laws and regulations, and this Policy when we obtain, use or otherwise handle your information.

## Age

The App may be used by people of all ages, including children. If you are under 18, please decide together with a parent or guardian whether to use the App, make purchases and share records. Where a child uses the App, a parent or guardian should make these choices.

## Information Stored on Your Device

Your bookmark (the state of a journey in progress), completed books, lessons, collected items and settings are stored on your device. They are not sent to our server. Deleting the App from your device also deletes these records. Records included in a device backup are handled according to your device and operating system settings (the Android version is set to be excluded from device backups).

On Android, so that purchased books and trades can be opened while offline, the App also stores on your device the products that have been checked, a matching value derived from the purchase token, and the time of the check.

## Records Synced Between Your Devices

To let you continue on other devices that use the same account, the App keeps a copy of your bookmark, completed books, lessons and collected items. The copy is stored in iCloud, provided by Apple Inc., on iPhone and iPad, and in Google Play Games Services, provided by Google LLC, on Android. It includes your chosen display language, achievements, counts of attempts and battles, a copy of the journey you did not choose, and the time the contents last changed. A journey for which records were shared also keeps the number of records sent. It does not include your sound settings, your answer about sharing records or your purchases. It is not sent to our server.

- Apple holds the iCloud copy in your account. We cannot see it.
- The Google Play Games Services copy is labelled with the cover of your current book and your progress. Google checks your games account and also collects usage and diagnostic data for Google Play Games Services.

This feature is on by default. To stop it, go to Settings, open Sync devices and choose This device only. The App then stops reading and writing the copy. On iPhone and iPad, the operating system may continue to keep the existing iCloud copy in sync between your devices. On Android, it no longer connects to Google Play Games Services from the next launch. To erase the copy too, do that on the same page before you choose This device only. Erasing the copy leaves the records on your device. You can also delete the App’s data in the Google Play Games settings.

## Purchase Checks

When you launch or return to the App, it asks the store for prices and the status of your purchases. This lets us unlock the books and trades you own, restore purchases and apply refunds. The App Store or Google Play handles payment. We do not receive your credit card number or other payment details.

- **Android**: The App sends the product IDs and purchase tokens of completed and pending purchases to our server, which verifies them with Google Play. If you have no purchases, it sends an empty list. While a purchase is awaiting payment or acknowledgement, we store its token in encrypted form. After verification we keep a value derived from the token (a hash) to recognise the same purchase, together with the product, purchase status and timestamps. Neither the token nor a person can be identified from this value. The IP address that reaches us with each request is used only to check that requests are not excessive; we keep no per-request access logs.
- **iPhone and iPad**: The App checks the purchase records issued by Apple on your device. They are not sent to our server.

## Ads

The App shows video ads from Google AdMob, provided by Google LLC, only when you choose to watch one. You choose each time, and you can continue without watching.

When you open Store & ads in Settings, reach a fork in the path or fight a battle, the App may check your consent status with Google and load an ad before you decide whether to watch it. In connection with this, the ad SDK may automatically collect the following information and send it to Google:

- your IP address and the approximate region inferred from it;
- device information (such as device model, OS version and language setting) and app-level identifiers;
- interactions with ads, such as views and taps; and
- diagnostic information about errors and performance.

Google uses this information for purposes such as ad delivery, measurement, analytics and fraud prevention. The App does not use advertising identifiers (the Android advertising ID or Apple’s IDFA). Personalized ads are turned off, and the App requests only ads with content suitable for all ages. The App also tells Google to treat every user as a child, regardless of age.

Where the law requires consent, we may ask for your consent regarding ads through a form provided by Google’s User Messaging Platform (UMP). Because the App tells Google to treat users as under the age of consent, this form may not be shown. When Ad privacy options appears in Store & ads, you can review your choice there at any time.

- Google Privacy Policy: <https://policies.google.com/privacy>
- How Google uses data for advertising: <https://policies.google.com/technologies/ads>

## Records Sent If You Choose “Share”

Before your first journey begins, the App asks you one time whether to share play records and error reports. Nothing is sent by default. Only if you choose “Share”, the App sends the following information to Google Analytics for Firebase and Firebase Crashlytics, provided by Google LLC:

- **Play records**: which book you opened, when a journey starts, is abandoned or is finished, whether you continued or set out again, the chapter you reached, wins and losses, the number of wins on that journey, the opponent and whether it was a boss, a range for the number of turns taken, difficulty, cards you were offered, the cards, trades and lessons you chose, whether a card was upgraded, whether you watched an ad and the result, where you chose the ad, the IDs of products you viewed and where you opened the offer, whether you started a purchase and how it ended, and your display language. When you buy an item, the product ID, name, price, currency and quantity may also be sent.
- **Error reports**: the screen where a problem occurred, the operation in progress, details of how the App ended, the book and chapter at that time, the display language, the app version, the error message with personal information masked, and the location of the operation (file name and line).
- **Information the services process automatically**: first launch, usage time, app and OS updates, free memory and storage, screen orientation, device model, OS version, app version, language, the approximate region inferred from your IP address, and an ID assigned to each installation of the App.

These records exclude your name, contact details, credit card number, purchase tokens, advertising identifiers and the contents of your bookmark. We use them as statistics to improve the game and fix problems, and not to identify individuals.

To stop, go to Settings, open Share play records and choose Don’t share. The App stops sending new records and deletes the Analytics ID. It may take until the next launch to turn off automatic error reporting and delete unsent reports from your device. This cannot recall records already sent or in transit. It leaves purchase checks and ad-related communication unchanged.

- Privacy and Security in Firebase: <https://firebase.google.com/support/privacy>

## Purposes of Use

We use the information described above for the following purposes:

- to provide the books and trades you have purchased, restore purchases and apply refunds;
- to prevent fraudulent purchases and misuse;
- to improve the game and fix problems (if you choose “Share”); and
- to respond to inquiries.

## Retention

| Information | Retention period |
|---|---|
| Play records (Google Analytics) | 14 months for user-level and event-level records. Statistics aggregated so that individuals cannot be identified remain after that |
| Error reports (Firebase Crashlytics) | 90 days, after which Google begins deleting them |
| Purchase tokens awaiting payment or acknowledgement (Android, encrypted) | Until acknowledgement or refund is settled; 3 days for purchases that cannot be found |
| Purchase hash, product, status and timestamps (Android) | For as long as we offer the App, because they are needed to verify and restore purchases |
| Google Play notification IDs | IDs more than 31 days old are deleted the next time a new notification is recorded |
| Recovery copies of the purchase verification server | 30 days |
| Contents of inquiries | For as long as needed to respond |

Retention of information held by each provider in connection with ads, Google Play Games Services and iCloud is governed by that provider’s terms.

## Disclosure to Third Parties and Outsourcing

We do not provide your information to third parties without your consent, except:

- where required by law;
- where we disclose information that cannot identify individuals, such as statistically processed data; or
- where we entrust handling to a contractor to the extent necessary to achieve the purposes of use.

We entrust the operation of the purchase verification server to Cloudflare, Inc. and the processing of play records and error reports to Google LLC. Information relating to ads, Google Play Games Services, iCloud and the stores is sent directly to the relevant provider (Google or Apple) and handled under that provider’s privacy policy.

- Apple Privacy Policy: <https://www.apple.com/legal/privacy/>
- Cloudflare Privacy Policy: <https://www.cloudflare.com/privacypolicy/>

## International Data Transfers

We are located in Japan. Information handled by Google, Apple and Cloudflare may be processed on servers located in the United States and other countries in accordance with each provider’s privacy policy.

## Security

We take necessary and appropriate measures to prevent leakage, loss of or damage to information. Communication between the App and our server is encrypted. Purchase tokens we hold are stored in encrypted form.

## Your Rights (Access, Correction and Deletion)

You may ask us to disclose, correct, delete or stop using the information we hold about you. Please contact us at the address below. Depending on the laws of your country or region (such as the EU General Data Protection Regulation), you may have further rights, including restriction of processing, data portability, objection, and lodging a complaint with a supervisory authority. We will respond in accordance with applicable law.

- We do not hold records linked to your name or contact details. If we cannot tell from your inquiry alone which records are yours, we will ask for the information needed to identify them and respond to the extent possible.
- Please leave credit card numbers and purchase tokens out of your message.
- Records on your device are deleted when you delete the App. You can erase the synced copy from Settings under Sync devices.
- We may be unable to delete information we are legally required to keep, or purchase records needed to prevent fraud and apply refunds. In that case we will tell you why.
- For deletion of information held by Google or Apple, please refer to each provider’s privacy policy and your device and account settings.

## Children’s Privacy

Children may use the App. The App does not collect names, addresses, email addresses, phone numbers, photos or precise location. Play records and error reports are sent only if “Share” is chosen. Ads are requested under child-directed treatment: no advertising identifiers, no personalization, and only content suitable for all ages. Sending can be stopped in Settings under Share play records. A parent or guardian may ask us, at the contact below, to review a child’s records, to delete them, and to stop further sending, and we will respond to the extent that we can identify which records they are.

## Changes to This Policy

We may revise this Policy in response to changes in the law or the App. When we do, we will post the revised Policy on this page and update the “Last updated” date. We will give notice in the App or on this page of any material change.

## Language

This Policy is prepared in Japanese, English and Simplified Chinese. In the event of any discrepancy between them, the Japanese version shall prevail to the extent permitted by applicable law.

## Contact

Marginal Gains, Inc.

Email: <info@marginalgains.jp>

Established: December 31, 2026

Last updated: January 1, 2027
