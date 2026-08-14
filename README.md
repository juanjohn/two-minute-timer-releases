# Two Minute Timer — releases

Downloadable builds of **Two Minute Timer**, a small Android timer app.

This repository carries **only release artifacts**. The source lives in a
separate private repository; this one exists so the app's built-in
**Check for updates** can reach a release without a credential — a private
repo's assets need authentication, and an APK that shipped a token would be
handing that token to anyone who unzipped it.

## Install

Grab the newest `.apk` from [Releases](../../releases/latest) and open it on
the phone. Android will ask you to allow installs from your browser or file
manager the first time.

Once a build with the updater (0.3.0 or newer) is installed, later updates are
easier: open the timer's settings (the ☰ on the card) and tap **Check**.

## What it is

A two-minute timer that fills the card as it runs, keeps counting when it
passes zero, and logs each finished run along the bottom edge. It needs no
network to tell the time — the only request it ever makes is the update check
above, and only when you ask for it.

Requires Android 7.0 or newer.
