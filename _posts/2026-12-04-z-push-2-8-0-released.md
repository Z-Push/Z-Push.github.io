---
title: "Z-Push 2.8.0 released"
---

Hello,

We have just released Z-Push **2.8.0**.

Install Z-Push 2.8.0 from the repo Releases (recommended): [Z-Push 2.8.0 release](https://github.com/Z-Hub/Z-Push/releases/tag/2.8.0).

This is the first release of the 2.8 series. It brings ActiveSync 16.1 to the IMAP backend, optional IMAP IDLE push and support for PHP 8.4, and includes all fixes from 2.7.4 to 2.7.8.

**Before upgrading**

- **PHP 8.3 or newer.** Z-Push 2.8 is developed and tested on PHP 8.3+. PHP's `imap` extension was removed in PHP 8.4; Z-Push now bundles php-imap2, which the IMAP backend uses automatically when the extension isn't installed.
- **ActiveSync 16.1.** The IMAP backend now announces ActiveSync 16.1 (2.7 announced 14.0), adding search (Find), drafts sync and newer calendar handling. Some devices switch to 16.1 on their next sync; others may keep using their current version until the account is re-added.
- **DAV certificate verification.** As in 2.7.7, the CalDAV and CardDAV backends verify the DAV server's TLS certificate (`DAV_SSL_VERIFY_AUTO`). Check this if you're upgrading from 2.7.6 or earlier.
- **New, optional settings.** All default to the existing behaviour, so existing config files keep working: `ICONV_OPTION`, `IMAP_USE_IDLE` (see the [IMAP IDLE wiki page](https://github.com/Z-Hub/Z-Push/wiki/IMAP-IDLE) for setup), `IMAP_RECEIVED`, `IMAP_SMIME_ENCRYPTED_FULL_MESSAGE`, `CALDAV_PATH_INCLUDE` / `_EXCLUDE`, `CARDDAV_PATH_INCLUDE` / `_EXCLUDE`, and `%d` (domain) in `LDAP_USER_DN`.

**Highlights**

- ActiveSync 16.1 for the IMAP backend: Find, drafts and appointments.
- IMAP IDLE push (optional). A big thank you to [cremenescu](https://github.com/cremenescu) for this work.
- php-imap2 bundled for PHP 8.4 and later.
- PEAR Mail 2.0.0, a colour mode for z-push-top, and include/exclude filters for discovered CalDAV calendars and CardDAV address books.

**Z-Push 2.7**

The 2.7 series now receives security fixes only. Its latest release is [2.7.8](/z-push-2-7-8-released/).

Thanks a lot to all Z-Push contributors! Your contributions are highly appreciated. A special thank you to [cremenescu](https://github.com/cremenescu), [rpc-scandinavia](https://github.com/rpc-scandinavia), [rfc4711](https://github.com/rfc4711), [muktsoen](https://github.com/muktsoen) and [mschering](https://github.com/mschering), whose work is new in this release.

Code changes since Z-Push 2.7.3, where the 2.8 development branch started: [https://github.com/Z-Hub/Z-Push/compare/2.7.3...2.8.0](https://github.com/Z-Hub/Z-Push/compare/2.7.3...2.8.0)

Please share your experiences (positive and negative) and give feedback on the [discussion post](https://github.com/Z-Hub/Z-Push/discussions/260)!

Greetings,<br>
Mat
