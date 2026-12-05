# SignConnect – Smart Communication Assistant for Deaf and Speech-Impaired Individuals

## 1. Project Overview

**SignConnect** is a mobile application designed to improve communication between Deaf individuals, people with speech impairments, and people who do not understand sign language.

The project focuses on Tanzania and aims to support communication through Speech-to-Text, Text-to-Speech, and Tanzania Sign Language (TSL) visual translation.

The application integrates speech technologies, camera-based hand tracking, and 3D sign language avatars to provide a more accessible and inclusive communication experience.

Our goal is to reduce everyday communication barriers and promote independence, accessibility, and social inclusion.

## 2. Project Objectives

- To develop a mobile communication assistant for Deaf and speech-impaired individuals.
- To convert spoken words into readable text.
- To convert typed text into speech.
- To provide visual Tanzania Sign Language representations using 3D avatars.
- To explore camera-based sign language recognition.
- To support essential communication resources in offline environments.
- To provide a simple and accessible user interface.

## 3. Main Features

### 3.1 Speech-to-Text
Converts spoken words into written text to support communication with Deaf and hard-of-hearing individuals.

### 3.2 Text-to-Speech
Converts typed messages into spoken audio, allowing users with speech impairments to communicate with other people.

### 3.3 Text-to-Sign Language
Uses 3D avatars to demonstrate selected Tanzania Sign Language signs based on available vocabulary and validated sign resources.

### 3.4 Sign Language Recognition
Uses the mobile device camera and hand-landmark detection technology to explore the recognition of hand movements and their conversion into readable text.

This feature is under development and requires further training and validation using genuine TSL datasets.

### 3.5 3D Sign Language Avatars
Integrates male and female 3D avatars to demonstrate sign language movements and improve visual communication.

### 3.6 Sign Language Vocabulary
Provides a collection of sign-language vocabulary and visual learning resources.

### 3.7 Translation History
Maintains a local history of previous translations for easier reference.

### 3.8 Accessibility and Settings
Provides application navigation and accessibility-related settings to improve the user experience.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Main programming language |
| MediaPipe | Hand landmark detection |
| Python | Planned machine-learning development |
| TensorFlow / Keras | Planned sign recognition model development |
| Android Speech Recognition | Speech-to-text |
| Flutter TTS | Text-to-speech |
| Blender | 3D avatar modelling and animation |
| GLB / glTF | 3D avatar model format |
| SQLite | Local database storage |
| Shared Preferences | Local application settings |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control and collaboration |

## 5. Application Architecture

SignConnect is designed around the following main components:

1. **Presentation Layer:** Flutter interface and application navigation.
2. **Speech Processing Layer:** Speech-to-text and text-to-speech functionality.
3. **Computer Vision Layer:** Camera input and hand-landmark detection.
4. **Sign Language Layer:** TSL vocabulary, visual resources and avatar demonstrations.
5. **Local Storage Layer:** Translation history and application preferences.


## 7. Installation and Setup

### Requirements

- Flutter SDK
- Dart SDK
- Android Studio or Android SDK
- Visual Studio Code
- Android device or emulator
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

```bash
cd signconnect
```

### Step 3: Install Dependencies

```bash
flutter pub get
```

### Step 4: Check the Development Environment

```bash
flutter doctor
```

### Step 5: Connect an Android Device

Enable USB debugging and connect your Android phone.

Check connected devices:

```bash
flutter devices
```

### Step 6: Run the Application

```bash
flutter run
```

## 8. Current Development Status

SignConnect is currently in the working prototype development and testing stage.

The following areas are being developed and improved:

- Flutter application interface and navigation.
- Speech-to-text and text-to-speech integration.
- Camera-based hand-landmark detection.
- Male and female 3D avatar integration.
- TSL vocabulary development and mapping.
- Avatar sign playback.
- Camera-based sign recognition.
- Translation history and application settings.
- Testing, debugging and performance improvements.

## 9. Future Improvements

The project aims to introduce:

- A trained machine-learning model for Tanzania Sign Language recognition.
- More accurate sign-to-text and sign-to-speech translation.
- Expanded and professionally validated TSL vocabulary.
- Natural 3D avatar animations, including hand, facial and body movements.
- Improved offline communication capabilities.
- Additional testing with Deaf individuals and qualified TSL practitioners.
- Improved accessibility and user experience.

## 10. Project Scope and Limitations

The application primarily focuses on Tanzania Sign Language and communication needs within the Tanzanian context.

The prototype does not yet provide complete or unrestricted sign language translation. Camera-based recognition is still experimental and requires a properly collected and validated TSL dataset.

The application is intended to complement existing communication methods and qualified sign-language interpreters rather than replace them.
