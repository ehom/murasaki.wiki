## Software Application Maturity Model

This page shows what each maturity level entails to become an internationalized MVP (minimal viable product).

|||
|--------|--------|
|Level 1: Minimal (i18n) support for all products| Level 2: Minimal support for all global products|
|Level 3: Advance Linguistic Support | Level 4: Support for Complex Text Languages|

### Level 1: Minimal (i18n) support for all products

✔️ Character Set Encoding

✔️ Canonical Data Representation

✔️ Externalization of Localizable Content



* Unicode
  * Transmit and Receive in UTF-8
  * Make sure you transmit with char encoding information
  * When receiving data, check for char encoding information
  * It's possible that the external system your app is communicating might not be transmitting in UTF-8. If that is the case, you will have to decode it (converting to UTF-8). See [iconv](https://en.wikipedia.org/wiki/Iconv).
  * Storage &mdash; save text data in UTF-8. Database encoding should be UTF-8.
  * When retrieving from a database, if database being retrieved is not in UTF-8 encoding, the app will need to convert to UTF-8.



### Level 2: Minimal support for all global products

✔️ Locale Resolution

✔️ Localization-ready Content

✔️ Locale-specific formatting



Also, it will need a way to resolve incoming locale usually originating from the current user.

Your application will need to have access to an i18n Service which will provide:
  * date/time formatting
  * number/currency formatting
  * percentage formatting

The i18n service for the Frontend (UI) could be one of the following:
  * React-Intl
  * JavaScript Intl
  * NodeJS Intl


### Level 3: Support for Use case specific G11n
Advanced Linguistics Support
* Plural Rules
* Gender
* Relative Date/Time Support
* Text Indexing

Language-specific Text Sorting
* Dictionary Sorting

### Level 4: Support for Complex Text Languages
Composite Text Languages
* Thai ไทย
* Korean 한글

Bi-directional languages
* Hebrew עברית
* Arabic العربیة
