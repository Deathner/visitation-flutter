# visitation desk check for Flutter

Confirms approved visitors at a secure facility desk. This repo is the Flutter version (Dart).

The desk captures a face and matches it to the pre-cleared visitor record before entry.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Going further

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Rough edges are mine; let me know and I'll patch them.
