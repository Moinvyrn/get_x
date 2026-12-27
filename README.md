# get_x: Crypto Portfolio Tracker

A small Flutter app for tracking a crypto portfolio, built to practise GetX state management and dependency injection against a live REST API.

![Flutter](.github/badges/flutter.svg)
![Dart](.github/badges/dart.svg)
![GetX](.github/badges/state-getx.svg)
![Platform](.github/badges/platform-android-ios.svg)
![License](.github/badges/license-mit.svg)

> Learning project. It works end to end, but it is a practice app rather than a finished product.

## Features

- Loads the list of coins and their USD prices from the [CryptoRank](https://cryptorank.io) `currencies` endpoint.
- "Add" dialog: pick a coin from a dropdown, enter an amount, and save it to your portfolio. Adding the same coin again increases its amount.
- Home screen shows the total portfolio value in USD and a list of tracked coins with price, amount and icon.
- Coin detail screen: price, 24h change (green/red), circulating, maximum and total supply, and a button to remove the coin.
- Tracked coins are saved with `shared_preferences`, so the portfolio survives app restarts.

## What the code demonstrates

- **GetX dependency injection**: `HttpService` and `AssetsController` are registered once with `Get.put()` at startup (`lib/utils.dart`) and fetched with `Get.find()` wherever they are needed.
- **Reactive state**: `RxList` / `RxBool` in the controller and `Obx` in the UI, so the balance and list update as soon as an asset is added or removed.
- **GetX navigation and dialogs**: `GetMaterialApp`, `Get.to()`, `Get.dialog()` and `Get.back()`.
- **Networking with Dio**: one configured `Dio` instance with a base URL and the API key as a default query parameter.
- **JSON models** for the API response (`lib/models/`).

## Tech stack

Flutter, Dart, [GetX](https://pub.dev/packages/get), [Dio](https://pub.dev/packages/dio), shared_preferences, google_fonts, intl.

## Project structure

```
lib/
├── main.dart                     # registers services/controllers, starts GetMaterialApp
├── const.dart                    # CryptoRank API key
├── utils.dart                    # Get.put() registration + coin icon URL helper
├── controllers/
│   └── assets_controller.dart    # coin list, tracked assets, totals, persistence
├── services/
│   └── http_service.dart         # Dio client for api.cryptorank.io/v1
├── models/                       # API response, coin data, tracked asset
├── pages/
│   ├── home_page.dart            # balance card + tracked coin list
│   └── coin_detail_page.dart     # price, 24h change, supply info, remove
└── widgets/
    └── features_button.dart      # "Add" button and the add-coin dialog
```

## Getting started

Requires the Flutter SDK (Dart 3.5 or newer).

```bash
git clone https://github.com/Moinvyrn/get_x.git
cd get_x
flutter pub get
flutter run
```

The app needs a CryptoRank API key. Put your own key in `lib/const.dart` (`CRYPTO_RANK_API_KEY`). Coin icons are loaded by name from the public [cryptocurrency-icons](https://github.com/ErikThiart/cryptocurrency-icons) repo, so some coins may show without an icon.

## About

Built by Mueen Aly, a mobile developer working with Flutter, Swift and Kotlin.
Portfolio: https://portfolio.mwien.com · GitHub: https://github.com/Moinvyrn

## License

[MIT](LICENSE)
