# Text recognition and classification

![Photo capture to Topic label](docs/project-cover.svg)

![Flutter](https://img.shields.io/badge/Flutter-f9d6df?style=flat) ![Dart](https://img.shields.io/badge/Dart-f9d6df?style=flat) ![ML Kit](https://img.shields.io/badge/ML_Kit-f9d6df?style=flat)

Take a photo of an article or select one from the gallery. The app extracts text on the device and sends the text to a classifier that returns a topic.

[App screens](#app-screens) · [Project slides](Clean%20Modern%20App%20Portfolio%20Mockup%20Presentation%20%281%29.pdf) · [Companion API](https://github.com/bestekucuk/Text-Classification-with-Feedforward-Neural-Networks)

## How it works

```mermaid
flowchart LR
    A[Camera or gallery] --> B[ML Kit OCR]
    B --> C[Recognized text]
    C --> D[Flask classifier]
    D --> E[Topic label]
```

[ML Kit](lib/ml.dart) handles image recognition. The [HTTP client](lib/utils/services/api_service.dart) sends JSON, so the model can be updated independently of the Flutter build. The recognized text leaves the device. Use a non-sensitive sample for testing.

## Run on Android

1. Install Flutter with Dart 3.2.3 or newer within the 3.x series. Start an Android emulator.
2. Start the [classification service](https://github.com/bestekucuk/Text-Classification-with-Feedforward-Neural-Networks#run-the-api) on your development machine.
3. Check [api_constants.dart](lib/utils/constants/api_constants.dart). The default `http://10.0.2.2:5000/api/classify` points from the Android emulator to the host. A physical phone requires a reachable address.

```sh
flutter doctor
flutter pub get
flutter run
```

Choose a clear photo with printed English text. If recognition works but the topic is missing, check the API separately using its POST example. The [response model](lib/utils/models/api_models.dart) expects `text` and `category`.

## App screens

![Flutter application screens, first set](https://github.com/bestekucuk/Text-Detection-Classification--MobileApp-WithFlutter/assets/73111871/9fc6c79d-264b-46bb-8ea6-622d3b2ada2f)

![Flutter application screens, second set](https://github.com/bestekucuk/Text-Detection-Classification--MobileApp-WithFlutter/assets/73111871/57901a8c-7489-4154-a538-3522941a0709)

## Proposed next steps

- Add explicit feedback for empty OCR results and API timeouts.
- Make the base URL configurable per build and use HTTPS outside local development.
