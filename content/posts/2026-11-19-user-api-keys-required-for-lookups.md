---
title: Applications will need a user API key for lookups from January 1, 2027
date: 2026-11-19
draft: false
author: Lukáš Lalinský
tags:
  - acoustid
  - api
  - breaking_change
---

Starting from January 1, 2027, lookups made by any application registered through acoustid.org will
need both the application key in the `client` parameter and the user's own key in the `user`
parameter. This lets me account for use per person rather than per application, which has
historically been a problem for larger open source applications.

A user key on its own, without a registered application, will be allowed a small number of lookups.
That is meant for personal scripts and for trying things out, not for running an application.

Commercial applications registered through acoustid.biz are not affected.

The user API key already exists. It is generated when a user signs in to the website, and until now
it has only been needed for submitting fingerprints.

If you maintain an application:

1. Add a setting where the user can paste their own key, and link them to the page where it is
   generated. If you already support submissions, you have this and the same key works.
2. Send it as the `user` parameter on `/v2/lookup`, alongside your `client` key.
3. Keep your application key. It is still required.

If you maintain an application and genuinely cannot make this change before January 1, get in touch
at [info@acoustid.org](mailto:info@acoustid.org).

If you use an application like this, sign in at acoustid.org, generate a key and paste it in. If you
have ever submitted fingerprints, you already have one.

Applications will also be able to get a user key without the user copying anything. The application
shows a link or a short code, the user signs in at acoustid.org, sees which application is asking and
approves it, and the key starts working. A key obtained this way only works with the application that
asked for it. This is being built now, and you can follow the progress in
[acoustid-server#297](https://github.com/acoustid/acoustid-server/issues/297).

This does not change the submission API.
