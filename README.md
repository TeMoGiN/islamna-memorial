# إسلامنا - صدقة جارية

A standalone copy of إسلامنا, made as a ongoing charity for the souls named on its
«عن التطبيق» page. It is the same app — the full Quran, the adhkar, the prayer times,
the qibla, the wird and the widget, all offline — with two differences:

- **Its own identity.** Package `com.temoogin.islamna.memorial`, so it installs beside
  the original and never touches its data.
- **It follows no releases.** There is no update check in this build: no feed address,
  no download, no installer hand-off, no release link, and no network call of any
  kind. Nothing here phones home.

The dedication on the About page is the owner's own wording, and it is not edited.

## Building

```
gradle assembleRelease -PversionName=1.0.0 -PversionCode=1
```

Signing is configured in `~/.nadi-signing.properties` (keystore, alias, and the
`signer=release` line); the release keystore itself is never in this repository.

## Licence

The app is free software under GPL-3.0; see `LICENSE`. The Quran text, the adhkar,
the fonts and the adhan recordings keep their own licences, listed inside the app on
the «المصادر» screen and in the `*-DATA.md` and `FONT-LICENCE.md` files here.
