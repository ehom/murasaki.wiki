## Software Application Maturity Model

This page spells out the stages that an app should go through to become an internationalized MVP (minimal viable product).

|||
|--------|--------|
|Level 0: Architecture | Level 1: Minimal i18n Support |
|Level 2: Advance Linguistic Support | Level 3: Complex Language Support |

### Level 0: Enabling the Architecture

* Unicode
  * Transmit and Receive in UTF-8
  * Make sure you transmit with char encoding information
  * When receiving data, check for char encoding information
  * It's possible that the external system your app is communicating might not be transmitting in UTF-8. If that is the case, you will have to decode it (converting to UTF-8). See [iconv](https://en.wikipedia.org/wiki/Iconv).
  * Storage &mdash; save text data in UTF-8. Database encoding should be UTF-8.
  * When retrieving from a database, if database being retrieved is not in UTF-8 encoding, the app will need to convert to UTF-8.

### Level 1: Enabling the Application

Your application will need to have access to an i18n Service which will provide:
  * date/time formatting
  * number/currency formatting
  * percentage formatting

The i18n service for the Frontend (UI) could be one of the following:
  * React-Intl
  * JavaScript Intl
  * NodeJS Intl

Also, it will need a way to resolve incoming locale usually originating from the current user.

### Level 2: Advance Linguistic Support
* Text Sorting (run time)
* Plural Rules
* Gender
* Relative Date/Time Support
