## My Notes

### Introduction to Internationalization ([YouTube](https://youtu.be/wMMMyZL0lwY))

**Internationalization**
> The design and development of a product that is enabled for target audiences that vary in culture, region, or language. Internationalization is sometimes abbreviated i18n because there are eighteen letters between the "I" and the "N" in the English word.

Source: https://www.w3.org/TR/i18n-glossary/#i

---

* Single Source Codebase

Internationalization -- 3 pillars
* Character and Encoding Support
  * Unicode: the Universal Character Set
  * Supporting all Modern written languages
* Enabling
  * Sorting English and non-English Text (`Intl.Collaborator`)
  * Using i18n APIs that are locale-aware
  * Unicode Locale Identifiers (`en`-`US`)
  * Date (locale neutral format: e.g., UTC) -> i18n API -> Locale Data
  * Locale comes from the Customer
* Externalization