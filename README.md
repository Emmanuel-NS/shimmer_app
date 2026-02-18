# Shimmer Loading Demo

This is a simple Flutter app that demonstrates the `Shimmer` widget, creating a polished loading effect often used while waiting for data. you must have seen in it apps like instagram or youtube especialy when your network is slow and you are waiting for the content to load.

it's there to enhance user experience by provinding placeholders of the content in animation way intead of showing blank spaces or spinner.

## Attributes

Here are the key attributes used in `Shimmer.fromColors`:
1. **baseColor**: The darker grey color you see most of the time (the background of the shimmer).
2. **highlightColor**: The lighter, moving gradient that creates the "shining" effect.
3. **child**: The actual widget structure (rows, columns, containers) that gets the shimmer effect applied to it.

## How to run it

1. Get dependencies: `flutter pub get`
2. Run the app: `flutter run`

## Notes

- I added a 3-second delay to simulate network latency so you can see the effect. normally, you would replace this with an actual API call when it comes to real apps.
- Press the refresh button to see it again.
- Screenshot of the final UI before and after loading:
  ### Before loading:
  ![Shimmer Effect list](screenshots/shimmer.png)
  ### After loading:
  ![real list of items](screenshots\loaded.png)

## References
- Shimmer package: https://pub.dev/packages/shimmer

