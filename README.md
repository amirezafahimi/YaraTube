# YaraTube

An Android video streaming app in Java, written as an internship project at Yara Information Technology in 2018. The interface is Persian and right-to-left.

## Features

- Home page with a header slider and rows of videos
- Categories, with a product list that loads page by page
- Product page with details and comments
- Full-screen video player (HLS streams, with ExoPlayer)
- Login with a phone number and a code, which is read from the SMS, or with a Google account
- Rating and comments for logged-in users
- Profile page: name, gender, birth date and a photo that can be cropped

## How it is built

The app uses the **MVP** pattern: each screen has a `Contract`, a `Presenter` and a `Fragment`. Presenters get their data from one `Repository`.

All paths are under `app/src/main/java/com/yaratech/yaratube/`.

| Path | Content |
|---|---|
| `data/model/` | API models |
| `data/source/remote/` | Retrofit client and API interface |
| `data/source/local/` | Room database with the logged-in user's data |
| `data/source/Repository.java` | One entry point for remote and local data |
| `ui/mainpage/` | Home, categories and the "more" menu |
| `ui/productlist/`, `ui/productdetails/` | Product list, product page and comments |
| `ui/player/` | Video player |
| `ui/login/` | Login dialogs |
| `ui/profile/` | Profile page |
| `util/Util.java` | API address, store id, page size and helper methods |

Libraries: Retrofit and Gson, Room, ExoPlayer, Google Sign-In, Glide, Hawk, Android Image Cropper, GravitySnapHelper, Android Support Library.

## Run

1. Clone the repository and open it in Android Studio.
2. In `app/build.gradle`, remove the `signingConfigs` block and the `signingConfig` line in `debug`. They point to a key file that is only on the original computer, so the build fails without this step.
3. Let Gradle sync, then run the `app` module on an emulator or phone (Android 4.0.3, API 15, or newer).

This is a 2018 project (Gradle 4.4, Android Gradle Plugin 3.1.3, Support Library 27). A recent Android Studio may need JDK 8 for Gradle, or an upgrade of these versions, before it builds.

The app needs the company's API (`BASE_URL` in `Util.java`). If that server is no longer online, the pages stay empty.

## Known limits

- In the "more" menu only the profile opens. "About us" and "Contact us" have no action yet.
