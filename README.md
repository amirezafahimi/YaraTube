# YaraTube

An Android video catalogue app in Java, written as an internship project at Yara Information Technology in 2018. The interface is Persian and right-to-left.

## Features

- Home page with a header slider and rows of videos
- Categories, with a product list that loads page by page
- Product page with details and comments
- Login with a phone number and a verification code
- Rating and comments for logged-in users

## How it is built

The app uses the **MVP** pattern: each screen has a `Contract`, a `Presenter` and a `Fragment`. Presenters get their data from one `Repository`.

All paths are under `app/src/main/java/com/yaratech/yaratube/`.

| Path | Content |
|---|---|
| `data/model/` | API models |
| `data/source/remote/` | Retrofit client and API interface |
| `data/source/local/` | Room database with the logged-in user |
| `data/source/Repository.java` | One entry point for remote and local data |
| `ui/mainpage/` | Home and categories |
| `ui/productlist/`, `ui/productdetails/` | Product list, product page and comments |
| `ui/login/` | Login dialogs |
| `util/AppConstants.java` | API address, store id and page size |

Libraries: Retrofit and Gson, Room, Glide, Hawk, GravitySnapHelper, Android Support Library.

## Run

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync, then run the `app` module on an emulator or phone (Android 4.0.3, API 15, or newer).

This is a 2018 project (Gradle 4.4, Android Gradle Plugin 3.1.3, Support Library 27). A recent Android Studio may need JDK 8 for Gradle, or an upgrade of these versions, before it builds.

The app needs the company's API (`BASE_URL` in `AppConstants.java`). If that server is no longer online, the pages stay empty.

## Known limits

- Videos do not play yet: the player is commented out in the product page layout, so the page shows only the picture.
- The Google login button has no action.
