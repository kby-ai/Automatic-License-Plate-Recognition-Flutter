<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# License Plate Recognition (ALPR/ANPR) SDK for Flutter

This repository contains a Flutter demo app for the KBY-AI automatic license plate recognition (ALPR/ANPR) SDK. The SDK uses deep learning to detect license plates and read the plate numbers in real time on mobile devices.

Use it to add license plate recognition (LPR) to cross-platform parking, access control, and vehicle management apps.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### License Plate Recognition SDK Repositories

  | No.      | Repository | SDK Details | Status |
  |------------------|------------------|------------------|------------------|
  | 1        | [LPR - Linux](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Docker)    | License Plate Recognition Linux SDK | Available |
  | 2        | [LPR - Docker](https://hub.docker.com/r/kbyai/license-plate-recognition)    | License Plate Recognition Docker Image | Available |
  | ➡️        | <b>[LPR - Flutter](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Flutter)</b>    | <b>License Plate Recognition Flutter SDK</b> | <b>Available</b> |
  | 4        | [LPR - C#](https://github.com/kby-ai/Automatic-License-Plate-Recognition-CSharp-.NET)    | License Plate Recognition C# SDK | Available |
  | 5        | [LPR - Android](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Android)    | License Plate Recognition Android SDK | Available |
  | 6        | [LPR - iOS](https://github.com/kby-ai/Automatic-License-Plate-Recognition-iOS)    | License Plate Recognition iOS SDK | Available |

> Explore more KBY-AI SDKs in the [KBY-AI product catalog](https://github.com/kby-ai/Product).

### Google Play

<a href="https://play.google.com/store/apps/details?id=com.kbyai.alpr_flutter" target="_blank">
  <img alt="Get it on Google Play" src="https://user-images.githubusercontent.com/125717930/230804673-17c99e7d-6a21-4a64-8b9e-a465142da148.png" height=80/>
</a>

## Screenshots

<p float="left">
  <img alt="Flutter license plate recognition screenshot 1" src="https://github.com/user-attachments/assets/d19998a8-9b94-47dd-86f5-a206e430d4cf" width=200/>
  <img alt="Flutter license plate recognition screenshot 2" src="https://github.com/user-attachments/assets/34be1181-fe83-4be0-b955-7c174961410b" width=200/>
  <img alt="Flutter license plate recognition screenshot 3" src="https://github.com/user-attachments/assets/4d17e31e-d1e0-492a-98bd-c34ed68c3a6a" width=200/>
</p>

<p float="left">
  <img alt="Flutter license plate recognition screenshot 4" src="https://github.com/user-attachments/assets/dc819a46-cdc7-4459-aca1-f94da8e1a14e" width=200/>
  <img alt="Flutter license plate recognition screenshot 5" src="https://github.com/user-attachments/assets/84f89d18-9c34-465e-a855-8c2b4467ce69" width=200/>
  <img alt="Flutter license plate recognition screenshot 6" src="https://github.com/user-attachments/assets/23645cc7-2f79-4deb-becd-2d88cb32c983" width=200/>
</p>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=sLBYxgMdXlA) to see it in action.

[![Flutter license plate recognition demo video](https://img.youtube.com/vi/sLBYxgMdXlA/0.jpg)](https://www.youtube.com/watch?v=sLBYxgMdXlA)

## SDK License

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Automatic-License-Plate-Recognition-Flutter/blob/1dbfc414f3386bd4132a333ac3a9b79dff93c213/lib/main.dart#L69-L78

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. Flutter Setup

This project has been tested with Flutter 3.35.7.
If Flutter is not installed, follow the [official Flutter installation guide](https://docs.flutter.dev/get-started/install).

### 2. Running the App

  Build and run this project in Android Studio on a physical Android device, not an emulator. Once it works, you are ready to integrate the SDK into your own project.
  Run the following commands:
  ```bash
  flutter clean
  flutter pub get
  flutter run
  ```  
To run the iOS app, follow the [Flutter iOS deployment guide](https://docs.flutter.dev/deployment/ios).

## About SDK

### 1. Setup

#### 1.1 Setting Up ALPR SDK

  > Android
  - Copy the SDK (`libttvalpr` folder) to the `android` folder of your project.
  - Add the SDK to your project in `settings.gradle`.
  ```dart
  include ':libttvalpr'
  ```

#### 1.2 Setting Up ALPR SDK Plugin

  - Copy the `alprsdk_plugin` folder to the root folder of your project.
  - Add the dependency to your `pubspec.yaml` file.
  ```dart
    alprsdk_plugin:
      path: ./alprsdk_plugin
  ```
  - Import the `alprsdk_plugin` package.
  ```dart
    import 'package:alprsdk_plugin/alprsdk_plugin.dart';
  ```

### 2. API Usage

#### 2.1 ALPRsdk Plugin

  - Activate the `AlprsdkPlugin` by calling the `setActivation` method:
  ```dart
    final _alprsdkPlugin = AlprsdkPlugin();
    ...
     await _alprsdkPlugin
            .setActivation(
                "o3AfDW+0LAb55qW354xp9ef/Twg1WumIcKaBQLydx+o7+8nuZSo4aL4vVGro3mNCLvo8C2OPNDjZ"
                "/8k+bvgbf8+QszGqG5ubjZOaREXO0Iw8pSepERy4HrWrS6I9ObjuttMUIRHBFNjIsT3RKH57mNv6"
                "1IXxewXlIA2oe5Vak/zaddoKKKcSW+iWJWqIa1MxGn8PpUD1riQS9RrO/cwZsiAJU+5+ekkkyP3C"
                "7eNZGzFfpmkLM55p2F98IMqWHjaMmX0klsNlxE/bdSJD8c2cS/+9DGLqiWb2FHz8FpR6sXjc+eGM"
                "bNtBd0YxqfAy+oeTVdPyw0E17lj+Hilw4L4C6Q==")
            .then((value) => facepluginState = value ?? -1);
  ```
  - Initialize the `AlprsdkPlugin`:
  ```dart
  await _alprsdkPlugin
            .init()
            .then((value) => alprpluginState = value ?? -1)
  ```
  - Extract plates using the `extractFaces` method:
  ```dart
  final plates = await _alprsdkPlugin.extractFaces(path: image.path)
  ```
