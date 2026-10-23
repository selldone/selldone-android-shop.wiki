# Selldone Android Shop

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/selldone-android-shop/master/readme/banner-selldone-android-shop.jpg" alt="Selldone Android Shop — native Android app for your Selldone online store" width="100%">
</p>

Selldone Android Shop is the open-source Android application for stores built on **Selldone®**. It is a native Java app that loads your shop's Progressive Web App in a WebView and adds native navigation, browser-based login, QR codes and push notifications. The same project powers [Selldone App Builder](https://selldone.com/app-builder), which builds and signs the app for merchants without any code.

## Start here

- **Merchant, no code?** Use the [App Builder](App-Builder).
- **Developer?** Read [Getting Started](Getting-Started), then [Build from Source](Build-from-Source).
- **Customizing the app?** See [Configuration](Configuration) and [Architecture](Architecture).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Pick App Builder or source and get your first build. |
| [App Builder](App-Builder) | How Selldone builds and signs the app on its servers. |
| [Build from Source](Build-from-Source) | Toolchain, keystore, Gradle wrapper, release builds, CI. |
| [Configuration](Configuration) | All store-specific values: shop name, app ID, versions, splash, signing. |
| [Architecture](Architecture) | WebView + PWA, the JavaScript bridge, login flow, notifications, project layout. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/selldone-android-shop/master/readme/android-app-screenshots.png" alt="Selldone Android app screenshots" width="100%">
</p>

## At a glance

| Item | Value |
|---|---|
| Language | Java (Android) |
| Min / target SDK | 21 / 28 |
| Build | Android Gradle Plugin 3.6.1, Gradle 5.6.4, JDK 8 |
| Content | `https://selldone.com/@{shop_name}?native=true` in a WebView |
| License | MIT |

## Where it fits

The app is a native shell around your shop's web storefront on Selldone. Products, basket, checkout and profile pages are the same storefront your customers use on the web, so store changes appear in the app without a new release.

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [storefront](https://github.com/selldone/storefront) — Production-ready Vue 3 storefront ([wiki](https://github.com/selldone/storefront/wiki)).
- [storefront-sdk](https://github.com/selldone/storefront-sdk) — Customer-facing API client ([wiki](https://github.com/selldone/storefront-sdk/wiki)).
- [components](https://github.com/selldone/components) — Vue 3 commerce components ([wiki](https://github.com/selldone/components/wiki)).
- [storefront-playground](https://github.com/selldone/storefront-playground) — Minimal Storefront SDK starter ([wiki](https://github.com/selldone/storefront-playground/wiki)).
- [All Selldone repositories](https://github.com/selldone)

## Next steps

- [Getting Started](Getting-Started)
- [App Builder](App-Builder)
- [Repository README](https://github.com/selldone/selldone-android-shop#readme)
