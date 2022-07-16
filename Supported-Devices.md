The classifications for support (unless contradicted in 'Notes') is:

* Author has a valid device to test this on (Currently possess: Linux, iOS, Android, Ubuntu Touch).
* Browser has good enough ECMAScript support and understands [service workers](https://web.dev/learn/pwa/service-workers/).

Supported devices will generally receive priority support, since they will have a higher impact range and are readily available for testing. Device also needs to make provisions for debugging progressive web apps.

# Desktop

Browser | OS | Supported | Notes
-|-|-|-
Webkit (Chrome-based)* | Cross-platform | :heavy_check_mark: |
Firefox | Cross-platform | :heavy_minus_sign: | Does not support 'installation' but still installs service worker.

# Mobile

Browser | OS | Supported | Notes
-|-|-|-
Safari | iOS (iPhone/iPad) | :heavy_check_mark: |
Chrome | Android | :heavy_check_mark: | Should work on older Androids (until 12), but latest is tested.
Firefox | Android | :heavy_minus_sign: | PWA mode is untested.
Morph | Ubuntu Touch | :heavy_check_mark: | [How to debug](https://docs.ubports.com/en/latest/appdev/webapp/webdebug.html). Use Webber to install as a full app until we host one. Runs old JS so will hit problems.

_* Author uses **Brave Browser**, which will be the variant this is verified with._