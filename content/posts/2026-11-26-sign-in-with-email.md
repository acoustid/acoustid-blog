---
title: Signing in with an email address
date: 2026-11-26
draft: false
author: Lukáš Lalinský
tags:
  - acoustid
---

You can now sign in to acoustid.org with an email address, without a MusicBrainz or Google account.
Enter the address on the [sign-in page][] and you get an email with a link and a six-digit code.
Either one signs you in. The first time, this creates a new account.

If you already have an account, add an email address on the [account page][]. Once it is
confirmed, you can sign in to the same account by email. If you sign in with Google using a Gmail or
Google Workspace address, the address is added automatically.

I added this mainly because of the [user API keys][user-keys] that applications will need from
January 1, 2027. Until now, getting one meant having a MusicBrainz or Google account first.

If something does not work, let me know at [info@acoustid.org][].

[sign-in page]: https://acoustid.org/login
[account page]: https://acoustid.org/api-key
[user-keys]: /posts/2026-11-19-user-api-keys-required-for-lookups/
[info@acoustid.org]: mailto:info@acoustid.org
