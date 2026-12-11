# Salat integration of precise_compass

Upstream: https://github.com/abdulwahed-s/precise_compass

Pinned source: `1eceedfdb12dedfe577d88ebb9e712ef495e6000`, package version 0.2.0, MIT license (retained in LICENSE). This local path dependency preserves the reviewed source and the native fixes below. Review and reapply them deliberately before updating upstream.

## Local changes

- iOS starts coarse location updates on the same CLLocationManager as heading, only with existing authorization, and stops them on stream cancellation. This supplies the context required for true heading.
- iOS forwards CLHeading.timestamp instead of stamping old readings with the callback time.
- iOS UI-rate heading uses kCLHeadingFilterNone. A stationary phone must keep delivering fresh samples because the host rejects readings older than two seconds. The Flutter host separately limits repaint notifications to roughly 30 per second.
- Android rejects cached fixes older than five minutes (or more than one second in the future) before deriving geomagnetic declination. The host first acquires a bounded fresh fix through Android LocationManager, the same cache used by the plugin.
- Removed pubspec screenshot metadata for marketing images not included in this vendored source subset.

The Flutter adapter requests location only when the user enables device heading; a location fix used for magnetic declination does not overwrite the selected prayer city. It accepts only finite true-north readings with known accuracy of at most 20 degrees and confidence of at least 0.35, with calibration/staleness fallbacks. It cancels subscriptions on page disposal and app suspension. Windows, Linux, macOS and browsers display the north-up bearing; this plugin does not provide their sensor implementation.

## Validation boundary

Pure-Dart adapter tests and web build pass. Physical Android/iOS heading accuracy, rotation/orientation, OS permission dialogs, stationary liveness, background/resume and battery use remain device acceptance checks. An Android/iOS native build has not been verified on this Windows session.
