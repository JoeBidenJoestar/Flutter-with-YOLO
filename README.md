# YOLO Flutter App Demonstration

## Dependencies

### Main Dependencies
- **flutter**: Flutter framework
- **ultralytics_yolo (^0.3.0)**: YOLO object detection package


## Setup Instructions

1. **Clone or navigate to the project directory**
   ```bash
   cd flutter_application_yolo
   ```

2. **Get dependencies**
   ```bash
   flutter pub get
   ```

3. **Set up the models folder**
   - Ensure the `assets/models/` folder exists (already created)
   - Place your YOLO model file (`yolo11n_int8.tflite`) in this folder

## Running the App

### Run on Android
```bash
flutter run
```

## Troubleshooting

- **Camera permissions not granted**: Ensure the app has camera permissions granted in device settings
- **YOLO model not found**: Verify that the model file is in `assets/models/` and `pubspec.yaml` includes the asset
- **Performance issues**: Consider reducing confidence threshold or using a different YOLO model
- **Dependencies not resolving**: Run `flutter pub get` or `flutter clean && flutter pub get`

