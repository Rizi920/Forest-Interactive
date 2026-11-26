# Cat Breeds Explorer (MVVM)

An Android app (Java) that lists cat breeds from [The Cat API](https://thecatapi.com/) and shows a details
screen with a photo, temperament and trait ratings. Built in 2019 as a take-home Android assessment
for Forest Interactive.

## Features

- Breed list from `GET /v1/breeds`, breed photo from `GET /v1/images/search`
- Details screen with a photo, origin and trait scores (adaptability, affection, grooming, intelligence, shedding, …)
- **MVVM architecture** with Android Architecture Components: ViewModels expose `LiveData`
  and repositories own the network calls

## Tech stack

Java · Android Architecture Components (ViewModel, LiveData) · Retrofit 2 · Gson · Glide · Material components

## Architecture

```
UI (Activities + Adapter)
      │ observes LiveData
ViewModels  (FetchAllCatBreedsViewModel, FetchBreedDetailsViewModel)
      │
Repositories (FetchAllBreedsRepository, FetchBreedDetailRepository)
      │
Retrofit APIService  →  api.thecatapi.com
```

## Getting started

1. Clone the repository and open the `InterviewTest` folder in Android Studio.
2. Let Android Studio sync Gradle. The project was written in 2019 against Android Gradle Plugin 3.x and the
   Support Library, so Android Studio may offer to upgrade the Gradle wrapper and plugin; accept the
   suggested upgrades if the sync fails on a recent IDE.
3. Run the `app` configuration on an emulator or device.

## License

[MIT](LICENSE)
