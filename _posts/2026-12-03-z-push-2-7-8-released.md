---
title: "Z-Push 2.7.8 released"
---

Hello,

We have just released Z-Push **2.7.8**.

Install Z-Push 2.7.8 from the repo Releases (recommended): [Z-Push 2.7.8 release](https://github.com/Z-Hub/Z-Push/releases/tag/2.7.8).

This release contains a security fix for the IMAP backend and general bug fixes, with no new major features. Everyone running 2.7.7 or earlier is encouraged to upgrade.

**Security fix**

- IMAP backend: when mail is sent with PHP's `mail()` (`IMAP_SMTP_METHOD = 'mail'`, the default), the sender address passed on to sendmail is now only used when it is a single plain address. Setups sending through SMTP are not affected. See the security advisory [GHSA-rp38-7qr6-8x6g](https://github.com/Z-Hub/Z-Push/security/advisories/GHSA-rp38-7qr6-8x6g) for details. Thanks to [p-w](https://github.com/p-w) for reporting it.

**Other fixes**

- Meeting invitations with dates Z-Push cannot parse no longer stop the whole sync.
- Emails that repeat headers which should appear only once (for example two `Subject:` lines) are handled correctly.

Thanks a lot to all Z-Push contributors! Your contributions are highly appreciated. A special thank you to [p-w](https://github.com/p-w), [BIT-Solutions-code](https://github.com/BIT-Solutions-code), [cremenescu](https://github.com/cremenescu) and [danielcolquitt](https://github.com/danielcolquitt), whose work is part of this release.

Code changes since Z-Push 2.7.7: [https://github.com/Z-Hub/Z-Push/compare/2.7.7...2.7.8](https://github.com/Z-Hub/Z-Push/compare/2.7.7...2.7.8)

Please share your experiences (positive and negative) and give feedback on the [discussion post](https://github.com/Z-Hub/Z-Push/discussions/259)!

Greetings,<br>
Mat
