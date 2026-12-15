# Smart Wearable how-to projects (ArkTS)

280 projects. Each entry: what it demonstrates, the distinctive HarmonyOS kits or system modules it uses, its GitHub topics, the SDK version and the repository URL. Every entry starts with `### <repo-name>`, so search this file for a keyword, kit or topic instead of reading it top to bottom.

## Contents

- [Sensors and Health](#sensors-and-health-sensors-and-health) (24)
- [Location and Maps](#location-and-maps-location-and-maps) (30)
- [Media and Audio](#media-and-audio-media-and-audio) (31)
- [Connectivity and Network](#connectivity-and-network-connectivity-and-network) (33)
- [Background and Notifications](#background-and-notifications-background-and-notifications) (17)
- [Data and Storage](#data-and-storage-data-and-storage) (27)
- [UI and Interaction](#ui-and-interaction-ui-and-interaction) (118)

## Sensors and Health (`sensors-and-health`)

### how-to-build-3d-watch-face-development
Procedural 3D watch-face DevEco Studio sample for HarmonyOS with animated hands and wrist-tilt lighting using ArkGraphics3D.
Kits: ArkGraphics3D, SensorServiceKit. Topics: 3d-graphics, arkgraphics3d, deveco-studio, harmonyos-next, huawei-watch, sensors, smartwatch, watch-face. URL: https://github.com/Explore-In-HMOS/how-to-build-3d-watch-face-development

### how-to-build-concurrent-lru-cache
Concurrent sensor cache DevEco Studio sample for Huawei Watch (HarmonyOS) using SendableLruCache, ArkTS locks and ASON serialization.
Kits: SensorServiceKit. Topics: concurrency, deveco-studio, harmonyos-next, huawei-watch, lru-cache, sensors, serialization, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-concurrent-lru-cache

### how-to-build-fused-sensor-inclinometer
Inclinometer DevEco Studio codelab for Huawei Watch (HarmonyOS) fusing accelerometer and gyroscope data with barometer compensation.
Kits: SensorServiceKit. Topics: accelerometer, barometer, deveco-studio, gyroscope, harmonyos-next, huawei-watch, inclinometer, sensor-fusion, sensor-service-kit, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-fused-sensor-inclinometer

### how-to-build-gesture-engine
Photo viewer DevEco Studio codelab for Huawei Watch (HarmonyOS) combining pinch/rotation gestures, swipes, buttons and accelerometer input.
Kits: InputKit, SensorServiceKit. Topics: accelerometer, deveco-studio, gesture-recognition, harmonyos-next, huawei-watch, image-viewer, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-gesture-engine

### how-to-build-urpc-health-reporter
URPC health reporting DevEco Studio sample for Huawei Watch (HarmonyOS) sending heart-rate and step snapshots.
Kits: RemoteCommunicationKit, SensorServiceKit. Topics: deveco-studio, harmonyos-next, health-data, heart-rate, huawei-watch, remote-communication-kit, smartwatch, urpc. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-urpc-health-reporter

### how-to-get-heart-rate-with-sensorkit
Heart-rate DevEco Studio codelab for Huawei Watch (HarmonyOS) sending Sensor Service Kit readings to a phone via Wear Engine (WearEngine).
Kits: SensorServiceKit, WearEngine. Topics: deveco-studio, harmonyos-next, heart-rate, huawei-watch, sensors, smartwatch, wear-engine, wearengine. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-get-heart-rate-with-sensorkit

### how-to-handle-multimodal-gestures
Multimodal input DevEco Studio codelab for Huawei Watch (HarmonyOS) combining touch, digital crown and wrist tilt.
Kits: ArkData, ArkGraphics2D, SensorServiceKit. Topics: accelerometer, deveco-studio, digital-crown, display-sync, gestures, harmonyos-next, huawei-watch, input-handling, sensor-service-kit, smartwatch. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-handle-multimodal-gestures

### how-to-implement-adaptive-haptics
Adaptive haptics DevEco Studio codelab for Huawei Watch (HarmonyOS) with preset checks and composite vibration fallbacks.
Kits: SensorServiceKit. Topics: deveco-studio, haptic-feedback, haptics, harmonyos-next, huawei-watch, sensor-service-kit, smartwatch, vibrator. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-implement-adaptive-haptics

### how-to-implement-realtime-inclinometer
Inclinometer DevEco Studio codelab for Huawei Watch (HarmonyOS) fusing accelerometer and gyroscope for pitch and roll.
Kits: SensorServiceKit. Topics: accelerometer, deveco-studio, gyroscope, harmonyos-next, huawei-watch, inclinometer, sensor-fusion, sensor-service-kit, sensors, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-implement-realtime-inclinometer

### how-to-implement-sun-exposure-risk
Sun exposure DevEco Studio codelab for Huawei Watch (HarmonyOS) fusing light and temperature sensors with haptic alerts.
Kits: SensorServiceKit. Topics: ambient-light, deveco-studio, harmonyos-next, health, huawei-watch, sensor-fusion, sensor-service-kit, smartwatch, temperature-sensor, vibrator. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-implement-sun-exposure-risk

### how-to-make-compass-app
Compass DevEco Studio sample for Huawei Watch (HarmonyOS) computing azimuth from rotation-vector sensor data.
Kits: SensorServiceKit. Topics: compass, deveco-studio, harmonyos-next, huawei-watch, rotation-vector, sensor-service-kit, sensors, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-make-compass-app

### how-to-make-fitness-tracker
Interval training timer DevEco Studio sample for HarmonyOS with work/rest periods, rounds and start/pause/reset.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, fitness, harmonyos-next, huawei-watch, interval-training, smartwatch, timer. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-make-fitness-tracker

### how-to-make-pulse-animation-console
Pulse animation DevEco Studio sample for Huawei Watch (HarmonyOS) with start/pause, BPM/FPS displays and styling.
Kits: core ArkUI/Ability kits only. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, performance-monitoring, smartwatch. SDK: HarmonyOS 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-make-pulse-animation-console

### how-to-make-pulse-ring
Animator pulse-ring DevEco Studio sample for Huawei Watch (HarmonyOS) with tap-to-pause, colors and light/dark themes.
Kits: core ArkUI/Ability kits only. Topics: animation, breathing-exercises, deveco-studio, harmonyos-next, huawei-watch, smartwatch, theming. URL: https://github.com/Explore-In-HMOS/how-to-make-pulse-ring

### how-to-make-smart-lux
Ambient light DevEco Studio sample for HarmonyOS with live lux readings and adaptive themes via Sensor Service Kit.
Kits: BackgroundTasksKit, SensorServiceKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, light-sensor, sensors, smartwatch, theming. SDK: HarmonyOS SDK 5.1.0. URL: https://github.com/Explore-In-HMOS/how-to-make-smart-lux

### how-to-make-sweet-match
Match-3 candy game DevEco Studio sample for Huawei Watch (HarmonyOS) with swipe swaps, combos and a score ring.
Kits: CryptoArchitectureKit, SensorServiceKit. Topics: animation, deveco-studio, game, gestures, harmonyos-next, huawei-watch, match-3, puzzle-game, smartwatch, vibrator. SDK: HarmonyOS SDK 6.0.2(22). URL: https://github.com/Explore-In-HMOS/how-to-make-sweet-match

### how-to-make-wrist-fishing
Wrist-flick fishing game DevEco Studio codelab for Huawei Watch (HarmonyOS) using accelerometer, gyroscope and haptics.
Kits: SensorServiceKit. Topics: canvas, deveco-studio, game, gesture-detection, haptics, harmonyos-next, huawei-watch, sensor-service-kit, sensors, smartwatch. SDK: HarmonyOS SDK 6.0.2(22). URL: https://github.com/Explore-In-HMOS/how-to-make-wrist-fishing

### how-to-show-heart-rate-with-body-sensor
Live heart-rate DevEco Studio sample for Huawei Watch (HarmonyOS) using Sensor Service Kit and body-sensor permissions.
Kits: SensorServiceKit. Topics: deveco-studio, harmonyos-next, heart-rate, huawei-watch, permissions, sensor-service-kit, sensors, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-show-heart-rate-with-body-sensor

### how-to-use-build-variant
Build variant DevEco Studio sample for Huawei Watch (HarmonyOS) using free/paid profiles in a step-counter app.
Kits: core ArkUI/Ability kits only. Topics: build-variants, deveco-studio, harmonyos-next, huawei-watch, hvigor, smartwatch, step-counter. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-build-variant

### how-to-use-magnetometer
Magnetometer DevEco Studio sample for Huawei Watch (HarmonyOS) showing field strength, interference and calibration.
Kits: SensorServiceKit. Topics: deveco-studio, harmonyos-next, huawei-watch, magnetic-field, magnetometer, sensors, smartwatch. SDK: HarmonyOS SDK 5.1.1(19). URL: https://github.com/Explore-In-HMOS/how-to-use-magnetometer

### how-to-use-particle-for-breath-exercises
Particle animation DevEco Studio sample for Huawei Watch (HarmonyOS) visualizing guided breathing cycles.
Kits: core ArkUI/Ability kits only. Topics: breathing-exercises, deveco-studio, harmonyos-next, huawei-watch, particle-animation, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-particle-for-breath-exercises

### how-to-use-qr-health-login-standalone
Standalone HarmonyOS watch DevEco Studio sample signing in to Health Kit with a QR code and reading steps.
Kits: ArkData, ImageKit, NetworkKit, ScanKit. Topics: account-kit, deveco-studio, device-code-flow, harmonyos-next, health-kit, huawei-watch, oauth2, qr-code, scan-kit, smartwatch, step-counter. URL: https://github.com/Explore-In-HMOS/how-to-use-qr-health-login-standalone

### how-to-use-sensorkit-in-wearable
Sensor and haptics DevEco Studio showcase for Huawei Watch (HarmonyOS) with live readings and vibration patterns.
Kits: LocalizationKit, SensorServiceKit. Topics: deveco-studio, device-capabilities, haptics, harmonyos-next, huawei-watch, sensor-service-kit, sensors, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-use-sensorkit-in-wearable

### how-to-use-wear-detection-for-workout
Wear detection DevEco Studio codelab for Huawei Watch (HarmonyOS) pausing workouts when the watch is off the wrist.
Kits: CryptoArchitectureKit, SensorServiceKit. Topics: deveco-studio, fitness, harmonyos-next, heart-rate, huawei-watch, sensor-service-kit, smartwatch, vibrator, wear-detection, workout-tracker. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-use-wear-detection-for-workout

## Location and Maps (`location-and-maps`)

### how-to-build-ability-start
Ability launch and deep-link DevEco Studio sample for Huawei Watch (HarmonyOS) with mock target abilities, launch options and results.
Kits: core ArkUI/Ability kits only. Topics: deep-linking, deveco-studio, harmonyos-next, huawei-watch, navigation, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-ability-start

### how-to-build-advanced-map-overlays
Map Kit overlays DevEco Studio sample for Huawei Watch (HarmonyOS) with custom arcs, animated route traces and dynamic markers.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, map-overlays, maps, route-animation, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-advanced-map-overlays

### how-to-build-coordinate-toolkit
Offline coordinate conversion DevEco Studio sample for Huawei Watch (HarmonyOS) with WGS84-to-GCJ02 conversion and distances.
Kits: MapKit. Topics: coordinates, deveco-studio, gcj02, harmonyos-next, huawei-watch, map-kit, smartwatch, wgs84. SDK: HarmonyOS SDK 5.1.0(21). URL: https://github.com/Explore-In-HMOS/how-to-build-coordinate-toolkit

### how-to-build-custom-tile-layers
Custom map-layer DevEco Studio sample for Huawei Watch (HarmonyOS) using Map Kit TileOverlay and digital crown navigation.
Kits: MapKit. Topics: deveco-studio, digital-crown, harmonyos-next, huawei-watch, map-kit, map-overlays, map-tiles, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-custom-tile-layers

### how-to-build-heat-map-explorer
Map visuals DevEco Studio sample for Huawei Watch (HarmonyOS) with heat zones, overlays, route tracking and POI markers using Map Kit.
Kits: CryptoArchitectureKit, LocationKit, MapKit. Topics: data-visualization, deveco-studio, geolocation, harmonyos-next, heatmap, huawei-watch, map-kit, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-heat-map-explorer

### how-to-build-location-utility-toolkit
Locale formatting DevEco Studio codelab for Huawei Watch (HarmonyOS) using Intl date, currency and plural rules.
Kits: LocalizationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, internationalization, locale, localization, localization-kit, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-location-utility-toolkit

### how-to-build-map-animation-studio
Map Kit marker animation DevEco Studio sample for Huawei Watch (HarmonyOS) with rotation, scaling, movement and playback controls.
Kits: ImageKit, MapKit. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, map-kit, map-markers, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-map-animation-studio

### how-to-build-map-camera-zoom
Map camera DevEco Studio codelab for Huawei Watch (HarmonyOS) with animated moves, multi-point framing, zoom and digital crown input.
Kits: MapKit. Topics: deveco-studio, digital-crown, harmonyos-next, huawei-watch, map-camera, map-kit, maps, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-map-camera-zoom

### how-to-build-map-geofence-runner
Running DevEco Studio codelab for Huawei Watch (HarmonyOS) using Map Kit place search and routing with Location Kit geofences.
Kits: CryptoArchitectureKit, LocationKit, MapKit. Topics: deveco-studio, geofencing, harmonyos-next, huawei-watch, location-kit, map-kit, running, smartwatch. SDK: HarmonyOS SDK (API 12+). URL: https://github.com/Explore-In-HMOS/how-to-build-map-geofence-runner

### how-to-build-map-overlay-config
Map overlay DevEco Studio codelab for Huawei Watch (HarmonyOS) with simulated hiking positions, waypoints and polygon checks.
Kits: MapKit. Topics: deveco-studio, geospatial, harmonyos-next, hiking, huawei-watch, map-kit, map-overlays, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-map-overlay-config

### how-to-build-multinav
Multi-stack navigation DevEco Studio codelab for Huawei Watch (HarmonyOS) using MultiNavPathStack and independent back stacks.
Kits: core ArkUI/Ability kits only. Topics: atomic-services, deveco-studio, harmonyos-next, huawei-watch, navigation, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-multinav

### how-to-build-plugin-routing-framework
Plugin-based routing DevEco Studio sample for Huawei Watch (HarmonyOS) with runtime widget registration and BuilderNode injection.
Kits: ArkWeb. Topics: deveco-studio, harmonyos-next, huawei-watch, mvvm, navigation, plugin-architecture, smartwatch. SDK: HarmonyOS SDK 6.1.1 (API 24). URL: https://github.com/Explore-In-HMOS/how-to-build-plugin-routing-framework

### how-to-build-poi-cluster-map
POI clustering DevEco Studio codelab for Huawei Watch (HarmonyOS) using Map Kit mass-point and cluster overlays.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, maps, marker-clustering, points-of-interest, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-poi-cluster-map

### how-to-build-round-form-navigator-and-paste-button
Round-screen task navigation DevEco Studio sample for Huawei Watch (HarmonyOS) with multi-step flows and clipboard use.
Kits: core ArkUI/Ability kits only. Topics: clipboard, deveco-studio, harmonyos-next, huawei-watch, navigation, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-round-form-navigator-and-paste-button

### how-to-build-route-tracker
Map route DevEco Studio codelab for Huawei Watch (HarmonyOS) with current location, tap-to-set destination and route polyline.
Kits: LocationKit, MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, location-kit, map-kit, maps, polyline, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-route-tracker

### how-to-build-trakinggo-on-harmonyos
Route tracking DevEco Studio sample for Huawei Watch (HarmonyOS) using Map Kit and Location Kit with time and distance.
Kits: ArkData, LocationKit, MapKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, location-kit, map-kit, route-tracking, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-trakinggo-on-harmonyos

### how-to-check-location-service-status
Location DevEco Studio codelab for Huawei Watch (HarmonyOS) checking the location switch and opening location settings.
Kits: LocationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, location, location-kit, permissions, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-check-location-service-status

### how-to-convert-address-and-cluster
Map Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) with reverse geocoding into addresses and marker clusters.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, maps, marker-clustering, reverse-geocoding, smartwatch. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-convert-address-and-cluster

### how-to-create-mapcircle-depends-with-current-location
Location-following map circle DevEco Studio sample for HarmonyOS phones and watches with live position updates.
Kits: LocationKit, MapKit. Topics: deveco-studio, geolocation, harmonyos-next, huawei-watch, location-kit, map-kit, map-overlays, smartwatch. SDK: HarmonyOS 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-create-mapcircle-depends-with-current-location

### how-to-create-radial-menu
Radial menu DevEco Studio codelab for Huawei Watch (HarmonyOS) with circular navigation and quick-access controls.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, navigation, radial-menu, smartwatch. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-create-radial-menu

### how-to-display-place-details-on-map
Map Kit starter DevEco Studio sample for HarmonyOS showing a predefined location and titled marker.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, map-markers, maps, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-display-place-details-on-map

### how-to-display-route-with-markers
Route DevEco Studio sample for Huawei Watch (HarmonyOS) drawing a route between two predefined map markers.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, map-markers, route-visualization, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-display-route-with-markers

### how-to-implement-routing
Map Kit route-drawing codelab for HarmonyOS with start/end markers, MapArcParams and map controller callbacks. Built with DevEco Studio.
Kits: LocationKit, MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, map-markers, map-overlays, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-implement-routing

### how-to-integrate-map-kit
Map Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) with MVVM, map types, camera moves and map screenshots.
Kits: ImageKit, MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, image-kit, map-kit, maps, mvvm, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-integrate-map-kit

### how-to-make-custom-marker-on-map
Map Kit custom-marker codelab for Huawei Watch (HarmonyOS) demonstrating how to place customized markers on a map. Built with DevEco Studio.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, map-kit, map-markers, maps, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-make-custom-marker-on-map

### how-to-make-following-app
Location-change DevEco Studio demo for Huawei Watch (HarmonyOS) with background tracking and distance alerts.
Kits: BackgroundTasksKit, LocationKit, MapKit. Topics: background-tasks, deveco-studio, haptics, harmonyos-next, huawei-watch, location, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-make-following-app

### how-to-manage-global-data-during-navigation
Navigation data DevEco Studio codelab for Huawei Watch (HarmonyOS) comparing globals, AppStorage and NavPathStack results.
Kits: core ArkUI/Ability kits only. Topics: appstorage, deveco-studio, harmonyos-next, huawei-watch, lifecycle, navigation, navpathstack, smartwatch, state-management. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-manage-global-data-during-navigation

### how-to-parse-gpx-file-for-third-party-map-api
GPX parsing DevEco Studio codelab for Huawei Watch (HarmonyOS) extracting route coordinates for a third-party map API.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, gpx, harmonyos-next, huawei-watch, maps, route-visualization, smartwatch, xml. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-parse-gpx-file-for-third-party-map-api

### how-to-properly-initialize-and-configure-map-kit
Map Kit setup DevEco Studio codelab for Huawei Watch (HarmonyOS): MapComponent init, city camera and lifecycle.
Kits: MapKit. Topics: deveco-studio, harmonyos-next, huawei-watch, lifecycle, map-kit, maps, mvvm, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-properly-initialize-and-configure-map-kit

### how-to-show-user-location
Location Kit DevEco Studio sample for HarmonyOS showing current latitude and longitude with geoLocationManager.
Kits: LocationKit. Topics: deveco-studio, geolocation, gps, harmonyos-next, huawei-watch, location-kit, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-show-user-location

## Media and Audio (`media-and-audio`)

### how-to-access-system-gallery-on-kids-watch
System gallery picker DevEco Studio codelab for Huawei Kids Watch using photoAccessHelper to select photos and videos without permissions.
Kits: MediaLibraryKit. Topics: deveco-studio, gallery, harmonyos-next, huawei-watch, kids-watch, media-library-kit, photo-picker, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-access-system-gallery-on-kids-watch

### how-to-build-animatable-transform
ArkUI animation DevEco Studio playground for Huawei Watch (HarmonyOS) with animatable properties, transforms and screen transitions.
Kits: BackgroundTasksKit, CoreFileKit, ImageKit. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, smartwatch, transforms, watch-face. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-animatable-transform

### how-to-build-crown-gesture-navigator
Gesture navigation DevEco Studio codelab for Huawei Watch (HarmonyOS) combining digital crown input and rotation for media controls.
Kits: AudioKit, CryptoArchitectureKit. Topics: deveco-studio, digital-crown, gesture-recognition, harmonyos-next, huawei-watch, media-controls, smartwatch. SDK: HarmonyOS SDK 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-build-crown-gesture-navigator

### how-to-build-haptic-coach
Rhythm coaching DevEco Studio sample for Huawei Watch (HarmonyOS) with synchronized audio/haptic cues and output-device routing.
Kits: AudioKit. Topics: audio-kit, deveco-studio, haptics, harmonyos-next, huawei-watch, rhythm, smartwatch, spatial-audio. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-haptic-coach

### how-to-build-media-creation-studio
Media Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) covering voice recording, AVPlayer replay and video-frame extraction.
Kits: AudioKit, CoreFileKit, CryptoArchitectureKit, ImageKit, LocalizationKit, MediaKit. Topics: audio-player, audio-recording, deveco-studio, harmonyos-next, huawei-watch, media-kit, smartwatch, video-processing. SDK: HarmonyOS SDK 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-build-media-creation-studio

### how-to-build-micro-poster-renderer
ArkGraphics2D DevEco Studio sample for Huawei Watch (HarmonyOS) with a RenderNode poster pipeline, gradients and shadows.
Kits: ArkGraphics2D, ImageKit. Topics: animation, arkgraphics2d, canvas, custom-rendering, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-micro-poster-renderer

### how-to-build-native-media-player
ArkWeb native video DevEco Studio sample for Huawei Watch (HarmonyOS) connecting HTML video to AVPlayer via XComponent.
Kits: ArkWeb, MediaKit. Topics: arkweb, deveco-studio, harmonyos-next, huawei-watch, media-kit, native-video, smartwatch, webview. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-native-media-player

### how-to-build-photo-thumbnail-engine
Image Kit thumbnail DevEco Studio sample for Huawei Watch (HarmonyOS) with round crops, rotation, scaling and metadata.
Kits: CoreFileKit, CryptoArchitectureKit, ImageKit, LocalizationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, image-kit, image-processing, smartwatch, thumbnails. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-photo-thumbnail-engine

### how-to-build-podcast-player
Podcast player DevEco Studio sample for Huawei Watch (HarmonyOS) with local/URL audio, AVPlayer, metadata and SoundPool feedback.
Kits: AudioKit, ImageKit, LocalizationKit, MediaKit, NetworkKit. Topics: audio-player, deveco-studio, event-driven, harmonyos-next, huawei-watch, media-kit, podcast, smartwatch. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-podcast-player

### how-to-build-screen-snapshot-tool
Component screenshot DevEco Studio sample for Huawei Watch (HarmonyOS) capturing selected UI components with overlay controls.
Kits: CoreFileKit, ImageKit, InputKit. Topics: deveco-studio, harmonyos-next, huawei-watch, image-kit, screenshots, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-screen-snapshot-tool

### how-to-build-visual-effects
Visual effects DevEco Studio showcase for Huawei Watch (HarmonyOS) with foreground blur, motion blur and image filters.
Kits: ArkGraphics2D, ImageKit. Topics: blur, deveco-studio, harmonyos-next, huawei-watch, image-processing, smartwatch, visual-effects. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-visual-effects

### how-to-build-voice-memo-recorder
Voice memo DevEco Studio sample for Huawei Watch (HarmonyOS) with on-watch recording, playback and saved recordings.
Kits: core ArkUI/Ability kits only. Topics: audio-player, audio-recording, deveco-studio, harmonyos-next, huawei-watch, smartwatch, voice-recorder. URL: https://github.com/Explore-In-HMOS/how-to-build-voice-memo-recorder

### how-to-build-volume-control-center
System volume DevEco Studio dashboard for Huawei Watch (HarmonyOS) with stream selection and live level controls.
Kits: AudioKit. Topics: audio-kit, deveco-studio, harmonyos-next, huawei-watch, smartwatch, volume-control. URL: https://github.com/Explore-In-HMOS/how-to-build-volume-control-center

### how-to-build-watch-media-player-with-playback-control
Media player DevEco Studio sample for Huawei Watch (HarmonyOS) using AVPlayer and AVSession for metadata and transport.
Kits: AVSessionKit, AudioKit, ImageKit, MediaKit. Topics: audio-player, avsession, deveco-studio, harmonyos-next, huawei-watch, media-controls, media-kit, smartwatch. SDK: HarmonyOS SDK (API 20+). URL: https://github.com/Explore-In-HMOS/how-to-build-watch-media-player-with-playback-control

### how-to-capture-offscreen-screenshot
Off-screen snapshot DevEco Studio codelab for Huawei Watch (HarmonyOS) rendering an @Builder to PixelMap and saving JPEG.
Kits: CoreFileKit, ImageKit. Topics: component-snapshot, deveco-studio, harmonyos-next, huawei-watch, image-kit, pixelmap, screenshot, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-capture-offscreen-screenshot

### how-to-capture-screenshot
Screenshot DevEco Studio codelab for Huawei Watch (HarmonyOS) capturing visible and off-screen components as PixelMap images with componentSnapshot.
Kits: ImageKit. Topics: component-snapshot, deveco-studio, harmonyos-next, huawei-watch, image-kit, pixelmap, screenshot, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-capture-screenshot

### how-to-convert-mediakit-units
Media Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) converting time units to extract video frames.
Kits: ImageKit, LocalizationKit, MediaKit. Topics: deveco-studio, frame-extraction, harmonyos-next, huawei-watch, media-kit, smartwatch, video. URL: https://github.com/Explore-In-HMOS/how-to-convert-mediakit-units

### how-to-generate-qr-code
QR code DevEco Studio sample for HarmonyOS using the QRCode component and Scan Kit for wearable interfaces.
Kits: ImageKit, ScanKit. Topics: deveco-studio, harmonyos-next, huawei-watch, qr-code, scan-kit, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-generate-qr-code

### how-to-handle-resource-cleanup-in-media-operations
Media cleanup DevEco Studio codelab for Huawei Watch (HarmonyOS) releasing AVPlayer and AVRecorder in every error path.
Kits: AudioKit, CoreFileKit, MediaKit. Topics: avplayer, avrecorder, core-file-kit, deveco-studio, error-handling, harmonyos-next, huawei-watch, media-kit, resource-cleanup, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-handle-resource-cleanup-in-media-operations

### how-to-implement-audio-routing
Audio routing DevEco Studio codelab for Huawei Watch (HarmonyOS) listing speaker and Bluetooth outputs and device changes.
Kits: AVSessionKit, AudioKit. Topics: audio, audio-kit, audio-routing, bluetooth, deveco-studio, harmonyos-next, huawei-watch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-implement-audio-routing

### how-to-implement-camera-kit-on-kids-watch
Camera Kit DevEco Studio codelab for Huawei Kids Watch using the cameraPicker system picker to take photos without requesting camera permission.
Kits: CameraKit. Topics: camera, camera-kit, camera-picker, deveco-studio, harmonyos-next, huawei-watch, kids-watch, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-camera-kit-on-kids-watch

### how-to-implement-custom-image-based-swiper-indicators
Swiper DevEco Studio codelab for Huawei Watch (HarmonyOS) replacing default indicators with custom image dots.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, page-indicator, smartwatch, swiper, ui-components. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-custom-image-based-swiper-indicators

### how-to-implement-fft
Radix-2 FFT DevEco Studio codelab for Huawei Watch (HarmonyOS) analysing live microphone audio with peak detection.
Kits: AudioKit. Topics: audio-kit, deveco-studio, dsp, fft, harmonyos-next, huawei-watch, signal-processing, smartwatch, spectrum-analyzer. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-implement-fft

### how-to-implement-peak-hold
Sound level meter DevEco Studio codelab for Huawei Watch (HarmonyOS) with dBFS levels and peak hold on a round gauge.
Kits: AudioKit. Topics: audio-kit, dbfs, deveco-studio, harmonyos-next, huawei-watch, microphone, peak-hold, signal-processing, smartwatch, sound-level-meter. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-implement-peak-hold

### how-to-make-sound-wave
Canvas animation codelab for Huawei Watch (HarmonyOS) generating simulated linear and circular sound-wave visualizations. Built with DevEco Studio.
Kits: CryptoArchitectureKit. Topics: animation, audio-visualization, canvas, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-make-sound-wave

### how-to-play-videos-from-url
URL video playback sample for HarmonyOS with user-entered streaming URLs and basic play/pause controls. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, streaming, video-player. URL: https://github.com/Explore-In-HMOS/how-to-play-videos-from-url

### how-to-record-audio-over-audio
Audio recording sample for Huawei Watch (HarmonyOS) demonstrating playback and continuation of a previous recording. Built with DevEco Studio.
Kits: AudioKit, CoreFileKit. Topics: audio-kit, audio-player, audio-recording, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-record-audio-over-audio

### how-to-record-voice
Minimal voice recorder DevEco Studio sample for HarmonyOS with quick microphone recording and local clip saving.
Kits: AudioKit, CoreFileKit, MediaKit. Topics: audio-recording, deveco-studio, harmonyos-next, huawei-watch, smartwatch, voice-recorder. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-record-voice

### how-to-share-resourcemanager-between-ability-and-components
ResourceManager sharing DevEco Studio codelab for Huawei Watch (HarmonyOS) with a singleton audio service.
Kits: LocalizationKit, MediaKit. Topics: avplayer, deveco-studio, harmonyos-next, huawei-watch, lifecycle, rawfile, resource-manager, smartwatch, uiability. SDK: HarmonyOS SDK 6.0.1(21) compatibility. URL: https://github.com/Explore-In-HMOS/how-to-share-resourcemanager-between-ability-and-components

### how-to-use-image-effect
Image-filter DevEco Studio sample for Huawei Watch (HarmonyOS) with sepia, grayscale and color adjustments.
Kits: ArkGraphics2D, ImageKit. Topics: deveco-studio, harmonyos-next, huawei-watch, image-filters, image-kit, image-processing, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-image-effect

### how-to-use-opuscodec
Opus codec DevEco Studio codelab for Huawei Watch (HarmonyOS) encoding and decoding live microphone audio.
Kits: AVSessionKit, AudioKit, CoreFileKit, MediaKit. Topics: audio-codec, audio-kit, avcodec, avsession-kit, cpp, deveco-studio, harmonyos-next, huawei-watch, ndk, opus, smartwatch. SDK: HarmonyOS Stage Model, AVCodec NDK. URL: https://github.com/Explore-In-HMOS/how-to-use-opuscodec

## Connectivity and Network (`connectivity-and-network`)

### how-to-build-2d-path-engine
ArkGraphics2D path DevEco Studio codelab for Huawei Watch (HarmonyOS) with stroke effects, path inspection and geometric transforms.
Kits: ArkGraphics2D, ImageKit. Topics: arkgraphics2d, deveco-studio, harmonyos-next, huawei-watch, path-rendering, smartwatch, vector-graphics. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-2d-path-engine

### how-to-build-arkweb-native-bridge
ArkWeb bridge DevEco Studio sample for Huawei Watch (HarmonyOS) with two-way JavaScript/ArkTS messaging and custom URL schemes.
Kits: ArkWeb. Topics: arkweb, deveco-studio, harmonyos-next, huawei-watch, interop, javascript-bridge, smartwatch, webview. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-arkweb-native-bridge

### how-to-build-bluetooth-device-dashboard
Bluetooth dashboard DevEco Studio codelab for Huawei Watch (HarmonyOS): scan devices, list paired ones and view profile states.
Kits: ConnectivityKit. Topics: a2dp, bluetooth, connectivity-kit, deveco-studio, device-discovery, harmonyos-next, hfp, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-bluetooth-device-dashboard

### how-to-build-bt-message-phonebook-bridge
Bluetooth phonebook/message bridge DevEco Studio sample for Huawei Watch (HarmonyOS) using SPP/RFCOMM with a companion phone.
Kits: ConnectivityKit. Topics: bluetooth, contacts, deveco-studio, harmonyos-next, huawei-watch, messaging, rfcomm, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-bt-message-phonebook-bridge

### how-to-build-network-usage-dashboard
Network diagnostics DevEco Studio sample for Huawei Watch (HarmonyOS) with metered status, certificate checks and mDNS discovery.
Kits: ArkData, NetworkKit, NotificationKit. Topics: certificates, deveco-studio, diagnostics, harmonyos-next, huawei-watch, mdns, networking, smartwatch. SDK: HarmonyOS SDK 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-build-network-usage-dashboard

### how-to-build-nfc-access-badge
NFC reader-mode DevEco Studio codelab for Huawei Watch (HarmonyOS) with NDEF badge parsing and NFC-A diagnostics.
Kits: ConnectivityKit. Topics: access-control, connectivity-kit, deveco-studio, harmonyos-next, huawei-watch, ndef, nfc, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-nfc-access-badge

### how-to-build-smart-push-dispatcher
Push Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) getting the push token, signing a JWT and sending notifications.
Kits: CryptoArchitectureKit, ImageKit, LocalizationKit, NetworkKit, NotificationKit, PushKit. Topics: deveco-studio, harmonyos-next, huawei-watch, jwt, notification-kit, push-kit, push-notifications, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-smart-push-dispatcher

### how-to-build-web-download-manager
ArkWeb download DevEco Studio codelab for Huawei Watch (HarmonyOS) with queued downloads, progress callbacks and metadata.
Kits: ArkWeb, BackgroundTasksKit. Topics: arkweb, deveco-studio, download-manager, harmonyos-next, huawei-watch, smartwatch, streaming, webview. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-web-download-manager

### how-to-build-web-file-keyboard
ArkWeb interaction DevEco Studio codelab for Huawei Watch (HarmonyOS): file selectors, keyboard control, menus and cookies.
Kits: ArkWeb, CoreFileKit, IMEKit. Topics: arkweb, deveco-studio, file-picker, harmonyos-next, huawei-watch, keyboard, smartwatch, webview. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-web-file-keyboard

### how-to-build-web-permission-console
ArkWeb permissions DevEco Studio sample for Huawei Watch (HarmonyOS): geolocation, media requests, dialogs and console logs.
Kits: ArkWeb. Topics: arkweb, debugging, deveco-studio, harmonyos-next, huawei-watch, permissions, smartwatch, webview. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-web-permission-console

### how-to-build-web-proxy-prefetcher
ArkWeb performance DevEco Studio codelab for Huawei Watch (HarmonyOS) with proxy settings, prefetching and back-forward cache.
Kits: ArkWeb. Topics: arkweb, caching, deveco-studio, harmonyos-next, huawei-watch, prefetching, proxy, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-web-proxy-prefetcher

### how-to-build-web-status-handler
ArkWeb status DevEco Studio sample for Huawei Watch (HarmonyOS) handling TLS errors, HTTP auth and client certificates.
Kits: ArkWeb. Topics: arkweb, deveco-studio, error-handling, harmonyos-next, http-authentication, huawei-watch, smartwatch, tls. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-web-status-handler

### how-to-check-network-connection
Network connectivity DevEco Studio sample for Huawei Watch (HarmonyOS) with connection status and disconnection updates.
Kits: ConnectivityKit, NetworkKit, TelephonyKit. Topics: connectivity, deveco-studio, harmonyos-next, huawei-watch, network-monitoring, networking, smartwatch. SDK: HarmonyOS SDK 5.0.21(18). URL: https://github.com/Explore-In-HMOS/how-to-check-network-connection

### how-to-control-smart-lights-with-harmonyos-and-mqtt
MQTT smart-light DevEco Studio demo connecting HarmonyOS and Android via a HiveMQ broker with two-way state sync.
Kits: core ArkUI/Ability kits only. Topics: android, deveco-studio, harmonyos-next, hivemq, iot, mqtt, smart-home. URL: https://github.com/Explore-In-HMOS/how-to-control-smart-lights-with-harmonyos-and-mqtt

### how-to-control-with-bluetooth
Bluetooth LE lighting DevEco Studio sample for HarmonyOS with device scanning, connection and on/off commands over BLE.
Kits: ConnectivityKit. Topics: bluetooth-low-energy, deveco-studio, gatt, harmonyos-next, iot, smart-lighting. URL: https://github.com/Explore-In-HMOS/how-to-control-with-bluetooth

### how-to-create-tcp-server
TCP socket server codelab for Huawei Watch (HarmonyOS) implementing a local HTTP echo server with on-screen request logging. Built with DevEco Studio.
Kits: NetworkKit. Topics: deveco-studio, harmonyos-next, http-server, huawei-watch, networking, smartwatch, sockets, tcp. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-create-tcp-server

### how-to-implement-countly-analytics
Countly analytics DevEco Studio codelab for Huawei Watch (HarmonyOS) with session and view tracking and custom events.
Kits: NetworkKit. Topics: analytics, countly, deveco-studio, event-tracking, harmonyos-next, huawei-watch, smartwatch, third-party-sdk. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-implement-countly-analytics

### how-to-implement-standalone-network-requests-background-tasks
Standalone networking DevEco Studio codelab for Huawei Watch (HarmonyOS): HTTP over Wi-Fi or cellular without a phone.
Kits: ArkData, BackgroundTasksKit, NetworkKit. Topics: background-tasks-kit, continuous-task, deveco-studio, harmonyos-next, http, huawei-watch, network-kit, smartwatch, standalone, work-scheduler. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-standalone-network-requests-background-tasks

### how-to-implement-tcp-connection
TCP socket DevEco Studio codelab for Huawei Watch (HarmonyOS) connecting to user-entered peer IPs on the same network.
Kits: NetworkKit. Topics: deveco-studio, harmonyos-next, huawei-watch, networking, smartwatch, sockets, tcp. SDK: HarmonyOS 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-implement-tcp-connection

### how-to-initiate-phone-calls-with-telephony-kit
Telephony Kit codelab for Huawei Watch (HarmonyOS) that opens the built-in dialer with makeCall and checks for a SIM card. Built with DevEco Studio.
Kits: TelephonyKit. Topics: deveco-studio, harmonyos-next, huawei-watch, phone-call, sim, smartwatch, telephony-kit. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-initiate-phone-calls-with-telephony-kit

### how-to-make-booklist
Remote book-list sample for HarmonyOS using HTTP requests, dynamic ArkUI list rendering and interactive swipe actions. Built with DevEco Studio.
Kits: RemoteCommunicationKit. Topics: deveco-studio, harmonyos-next, http-client, huawei-watch, lists, remote-communication-kit, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-make-booklist

### how-to-make-p2p-wifi-connection
Wi-Fi Direct DevEco Studio sample for HarmonyOS with P2P group creation, host/client modes and peer discovery.
Kits: ConnectivityKit. Topics: deveco-studio, device-discovery, harmonyos-next, huawei-watch, networking, p2p, smartwatch, wifi-direct. SDK: HarmonyOS. URL: https://github.com/Explore-In-HMOS/how-to-make-p2p-wifi-connection

### how-to-make-pagination
API pagination DevEco Studio sample for Huawei Watch (HarmonyOS) using ArcList or List with next/previous controls.
Kits: RemoteCommunicationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, lists, pagination, remote-communication-kit, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-make-pagination

### how-to-make-rest-api-calls-with-network-kit-in-arkts
REST API DevEco Studio codelab for Huawei Watch (HarmonyOS) with GET, POST, PUT and DELETE via Network Kit.
Kits: NetworkKit. Topics: deveco-studio, harmonyos-next, http, huawei-watch, mvvm, network-kit, networking, rest-api, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-make-rest-api-calls-with-network-kit-in-arkts

### how-to-scan-ble
BLE scanning and advertising DevEco Studio codelab for Huawei Watch (HarmonyOS) with RSSI-based proximity feedback.
Kits: ConnectivityKit. Topics: ble-advertising, bluetooth-low-energy, deveco-studio, device-discovery, harmonyos-next, huawei-watch, rssi, smartwatch. SDK: HarmonyOS SDK 5.1.0. URL: https://github.com/Explore-In-HMOS/how-to-scan-ble

### how-to-scan-nearby-devices-by-nearlink-kit
NearLink device discovery sample for HarmonyOS with live scanning, nearby device lists and RSSI signal-strength monitoring. Built with DevEco Studio.
Kits: NearLinkKit. Topics: deveco-studio, device-discovery, harmonyos-next, huawei-watch, iot, nearlink, rssi, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-scan-nearby-devices-by-nearlink-kit

### how-to-send-graphql-requests
GraphQL HTTP request DevEco Studio codelab for HarmonyOS with examples using no variables, static variables and dynamically supplied query variables.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, graphql, harmonyos-next, http-client, huawei-watch, smartwatch. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-send-graphql-requests

### how-to-track-http-request-progress
HTTP progress DevEco Studio codelab for Huawei Watch (HarmonyOS) tracking file download and upload progress with Network Kit request events.
Kits: CoreFileKit, NetworkKit. Topics: deveco-studio, download, harmonyos-next, http, huawei-watch, network-kit, progress-tracking, smartwatch, upload. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-track-http-request-progress

### how-to-use-call-service-kit
CallServiceKit DevEco Studio codelab for HarmonyOS with simulated VoIP calls, call states and mute/speaker controls.
Kits: AVSessionKit, CallServiceKit, ImageKit, TelephonyKit. Topics: call-service-kit, deveco-studio, harmonyos-next, huawei-watch, smartwatch, telephony, voip. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-call-service-kit

### how-to-use-hce
Host card emulation DevEco Studio demo for Huawei Watch (HarmonyOS) with NFC payment flows and cards in ArkData RDB.
Kits: ArkData, ConnectivityKit. Topics: arkdata, card-emulation, connectivity-kit, deveco-studio, harmonyos-next, hce, huawei-watch, nfc, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-hce

### how-to-use-network-kit
Network Kit DevEco Studio playground for HarmonyOS testing HTTP requests, TCP sockets and WebSocket messages.
Kits: NetworkKit. Topics: deveco-studio, harmonyos-next, http-client, huawei-watch, network-kit, smartwatch, tcp, websocket. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-network-kit

### how-to-use-nfc-tag
NFC tag DevEco Studio demo for Huawei Watch (HarmonyOS) with foreground reader mode and tag UID display.
Kits: ConnectivityKit. Topics: connectivity-kit, deveco-studio, device-capabilities, harmonyos-next, huawei-watch, nfc, nfc-tags, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-nfc-tag

### how-to-use-web-socket
WebSocket DevEco Studio codelab for HarmonyOS demonstrating connection states, bidirectional messages and real-time communication debugging.
Kits: NetworkKit. Topics: deveco-studio, harmonyos-next, huawei-watch, networking, realtime, smartwatch, websocket. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-web-socket

## Background and Notifications (`background-and-notifications`)

### how-to-build-ability-trigger-skills
Health reminder DevEco Studio codelab for Huawei Watch (HarmonyOS) chaining reminderAgentManager alarms and WantAgent skill intents.
Kits: BackgroundTasksKit, NotificationKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, intents, reminders, smartwatch. SDK: HarmonyOS SDK 6.1.1 (API 12+, stage model). URL: https://github.com/Explore-In-HMOS/how-to-build-ability-trigger-skills

### how-to-build-background-task-scheduler
Background weather sync DevEco Studio sample for Huawei Watch (HarmonyOS) using WorkSchedulerExtensionAbility and cached preferences.
Kits: ArkData, BackgroundTasksKit, NetworkKit. Topics: arkdata, background-tasks, deveco-studio, harmonyos-next, huawei-watch, smartwatch, weather, work-scheduler. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-background-task-scheduler

### how-to-build-fault-log-extension
FaultLogExtensionAbility DevEco Studio sample for Huawei Watch (HarmonyOS) with crash/ANR processing and queued telemetry.
Kits: core ArkUI/Ability kits only. Topics: background-tasks, crash-reporting, deveco-studio, harmonyos-next, huawei-watch, logging, smartwatch, telemetry. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-fault-log-extension

### how-to-build-live-widget-factory
Form Kit weather widget DevEco Studio demo for Huawei Watch (HarmonyOS) with widget lifecycle callbacks and live forms.
Kits: ArkData, FormKit. Topics: deveco-studio, form-kit, harmonyos-next, huawei-watch, lifecycle, smartwatch, weather, widgets. SDK: HarmonyOS SDK (API 20+). URL: https://github.com/Explore-In-HMOS/how-to-build-live-widget-factory

### how-to-build-rich-notification-center
Notification Kit DevEco Studio sample for Huawei Watch (HarmonyOS) with grouped messages, custom layouts and inline actions.
Kits: NotificationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, notification-kit, notifications, quick-reply, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-rich-notification-center

### how-to-build-shape-segment-button
Workout selector DevEco Studio sample for HarmonyOS wearables with ArkUI shape masks, segmented controls and widget previews.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, segmented-control, shapes, smartwatch, widgets. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-shape-segment-button

### how-to-create-calender-picker-in-wearable
Custom calendar picker for Huawei Watch (HarmonyOS) with compact month, year and day selection in ArkUI. Built with DevEco Studio.
Kits: CalendarKit. Topics: calendar, date-picker, deveco-studio, harmonyos-next, huawei-watch, smartwatch, ui-components. SDK: HarmonyOS 5.0.39 Beta2 SDK. URL: https://github.com/Explore-In-HMOS/how-to-create-calender-picker-in-wearable

### how-to-create-card-widgets
Watch card-widget DevEco Studio sample for HarmonyOS with a 2x3 widget and two-way data updates with the app.
Kits: ArkData, FormKit, IPCKit, SensorServiceKit. Topics: data-binding, deveco-studio, form-kit, harmonyos-next, huawei-watch, smartwatch, widgets. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-create-card-widgets

### how-to-download-file
Download workflow DevEco Studio sample for Huawei Watch (HarmonyOS) with pause/resume/cancel and progress notifications.
Kits: BackgroundTasksKit, NotificationKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, notification-kit, notifications, smartwatch. SDK: HarmonyOS SDK 5.1.0. URL: https://github.com/Explore-In-HMOS/how-to-download-file

### how-to-implement-self-refreshing-widget
Self-refreshing widget DevEco Studio sample for Huawei Watch (HarmonyOS) with scheduled FormExtensionAbility updates.
Kits: ArkData, CryptoArchitectureKit, FormKit. Topics: arkdata, deveco-studio, form-kit, harmonyos-next, huawei-watch, smartwatch, widgets. URL: https://github.com/Explore-In-HMOS/how-to-implement-self-refreshing-widget

### how-to-implement-widget-refresh-cycle
Service widget DevEco Studio codelab for Huawei Watch (HarmonyOS) refreshing on a fixed cycle with updateDuration and one-shot setFormNextRefreshTime.
Kits: ArkData, FormKit. Topics: deveco-studio, form-kit, harmonyos-next, huawei-watch, service-widget, smartwatch, widget. URL: https://github.com/Explore-In-HMOS/how-to-implement-widget-refresh-cycle

### how-to-make-bluetooth-connectivity-monitor
Bluetooth state DevEco Studio sample for Huawei Watch (HarmonyOS) with ON/OFF updates and notifications.
Kits: BackgroundTasksKit, ConnectivityKit, NotificationKit. Topics: background-tasks, bluetooth, connectivity, deveco-studio, harmonyos-next, huawei-watch, notifications, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-make-bluetooth-connectivity-monitor

### how-to-send-timed-notification
Scheduled notification codelab for HarmonyOS using agent-powered reminders to create reminders and deliver notifications. Built with DevEco Studio.
Kits: BackgroundTasksKit, NotificationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, notification-kit, notifications, reminders, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-send-timed-notification

### how-to-use-background-task
Transient background task codelab for HarmonyOS demonstrating timed execution after the app leaves the foreground. Built with DevEco Studio.
Kits: BackgroundTasksKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, smartwatch, task-scheduling. SDK: HarmonyOS SDK 5.1.0. URL: https://github.com/Explore-In-HMOS/how-to-use-background-task

### how-to-use-background-tasks-kit
Background weather refresh DevEco Studio sample for Huawei Watch (HarmonyOS) using deferred tasks.
Kits: BackgroundTasksKit. Topics: background-tasks, deveco-studio, harmonyos-next, huawei-watch, smartwatch, task-scheduling, weather. SDK: HarmonyOS SDK 5.0.2(18). URL: https://github.com/Explore-In-HMOS/how-to-use-background-tasks-kit

### how-to-use-battery-kit
Battery monitor app and widget DevEco Studio sample for Huawei Watch (HarmonyOS): charge, health and temperature.
Kits: FormKit. Topics: battery, battery-kit, deveco-studio, harmonyos-next, huawei-watch, smartwatch, system-monitoring, widgets. SDK: HarmonyOS SDK 6.0.0. URL: https://github.com/Explore-In-HMOS/how-to-use-battery-kit

### how-to-use-notifications
Interactive notification DevEco Studio codelab for HarmonyOS using WantAgent to launch pages and trigger actions from notification taps and buttons.
Kits: NotificationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, notification-kit, notifications, smartwatch, wantagent. URL: https://github.com/Explore-In-HMOS/how-to-use-notifications

## Data and Storage (`data-and-storage`)

### how-to-build-auto-clear-storage-manager
Auto-clear storage DevEco Studio codelab for Huawei Watch (HarmonyOS) deleting the oldest database rows once a size limit is reached.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, relational-database, smartwatch, storage-management. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-auto-clear-storage-manager

### how-to-build-cloud-file-sync
Offline-first file sync DevEco Studio codelab for Huawei Watch (HarmonyOS) with queued transfers, retries and conflict handling.
Kits: CoreFileKit. Topics: cloud-storage, deveco-studio, file-sharing, file-sync, harmonyos-next, huawei-watch, offline-first, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-cloud-file-sync

### how-to-build-data-ability-operations
Health-data sync DevEco Studio sample for Huawei Watch (HarmonyOS) with atomic RDB batches and resumable watch-to-phone workflows.
Kits: ArkData. Topics: data-sync, deveco-studio, harmonyos-next, health-data, huawei-watch, relational-database, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-data-ability-operations

### how-to-build-data-serializer
Data serialization DevEco Studio sample for Huawei Watch (HarmonyOS) with XML health records, binary buffers and decimal-safe math.
Kits: ArkData. Topics: arkts-utils, binary-data, deveco-studio, harmonyos-next, huawei-watch, serialization, smartwatch, xml. SDK: HarmonyOS SDK 5.0.0(12). URL: https://github.com/Explore-In-HMOS/how-to-build-data-serializer

### how-to-build-js-stepper-toolbar
Watch-face setup wizard DevEco Studio sample for HarmonyOS wearables with a stepper, live preview and persistent dial settings.
Kits: ArkData. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, state-persistence, stepper, watch-face. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-js-stepper-toolbar

### how-to-build-jwt-with-crypto-kit
JWT signing DevEco Studio codelab for Huawei Watch (HarmonyOS) using Crypto Architecture Kit PS256 signatures for an access token.
Kits: CryptoArchitectureKit, NetworkKit. Topics: crypto-architecture-kit, deveco-studio, harmonyos-next, huawei-watch, jwt, network-kit, oauth2, rsa-pss, security, smartwatch. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-build-jwt-with-crypto-kit

### how-to-build-local-database
ArkData relational database DevEco Studio codelab for Huawei Watch (HarmonyOS) using workout records for local persistence.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, relational-database, smartwatch, workout-tracker. SDK: | HarmonyOS |. URL: https://github.com/Explore-In-HMOS/how-to-build-local-database

### how-to-build-network-firewall-tester
ArkData RDB DevEco Studio sample for Huawei Watch (HarmonyOS) storing and querying firewall-test records with null handling.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, relational-database, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-build-network-firewall-tester

### how-to-build-platform-integration-test
Integration test DevEco Studio suite for Huawei Watch (HarmonyOS) covering input methods, Huawei ID, push and certificates.
Kits: AccessibilityKit, AccountKit, ArkData, CoreFileKit, DeviceCertificateKit, IMEKit, LocalizationKit, MultimodalAwarenessKit, PushKit. Topics: deveco-studio, diagnostics, harmonyos-next, huawei-watch, integration-testing, smartwatch, test-automation. SDK: HarmonyOS 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-platform-integration-test

### how-to-build-state-persistence
ArkUI state DevEco Studio codelab for Huawei Watch (HarmonyOS): PersistenceV2, State/Prop/Link, AppStorage and Environment.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, state-management, state-persistence. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-state-persistence

### how-to-decrypt-with-publickey
RSA public-key decryption codelab for Huawei Watch (HarmonyOS) using Crypto Architecture Kit with RSA/ECB/PKCS1Padding. Built with DevEco Studio.
Kits: CryptoArchitectureKit. Topics: crypto-framework, cryptography, deveco-studio, harmonyos-next, huawei-watch, rsa, smartwatch. SDK: HarmonyOS SDK 5.1.0. URL: https://github.com/Explore-In-HMOS/how-to-decrypt-with-publickey

### how-to-generate-symmetric-keys
Symmetric key generation codelab for Huawei Watch (HarmonyOS) creating 3DES and HMAC keys with Crypto Architecture Kit. Built with DevEco Studio.
Kits: CryptoArchitectureKit. Topics: 3des, cryptography, deveco-studio, harmonyos-next, hmac, huawei-watch, key-generation, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-generate-symmetric-keys

### how-to-implement-huks-attestation
Device attestation DevEco Studio codelab for Huawei Watch (HarmonyOS) using HUKS key attestation and certificate checks.
Kits: DeviceCertificateKit, LocalizationKit, UniversalKeystoreKit. Topics: deveco-studio, device-certificate-kit, harmonyos-next, huawei-watch, huks, key-attestation, security, smartwatch, universal-keystore-kit. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-implement-huks-attestation

### how-to-implement-local-file-storage
Quick notes DevEco Studio codelab for Huawei Watch (HarmonyOS) with Core File Kit atomic writes and storage monitoring.
Kits: CoreFileKit. Topics: core-file-kit, deveco-studio, file-storage, harmonyos-next, huawei-watch, mvvm, sandbox, smartwatch, state-management-v2, taskpool. SDK: HarmonyOS SDK 5.1.0(18) or later. URL: https://github.com/Explore-In-HMOS/how-to-implement-local-file-storage

### how-to-implement-pin-protection
PIN protection DevEco Studio codelab for Huawei Watch (HarmonyOS) that locks app content behind the device PIN and locks again in the background.
Kits: CryptoArchitectureKit, UserAuthenticationKit. Topics: app-lock, deveco-studio, harmonyos-next, huawei-watch, pin, security, smartwatch, user-authentication-kit. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-pin-protection

### how-to-implement-screenshot-prevention
Screenshot prevention DevEco Studio codelab for Huawei Watch (HarmonyOS) using setWindowPrivacyMode on sensitive screens.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, screenshot-prevention, security, smartwatch, window-privacy. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-screenshot-prevention

### how-to-implement-scroll-to-load-with-rdb
Scroll-to-load DevEco Studio codelab for Huawei Watch (HarmonyOS) paging rows from a relational database.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, infinite-scroll, pagination, rdb, relational-store, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-implement-scroll-to-load-with-rdb

### how-to-implement-secure-storage-with-asset-store-kit
Asset Store Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) adding, updating and deleting secrets such as tokens.
Kits: AssetStoreKit. Topics: asset-store-kit, deveco-studio, harmonyos-next, huawei-watch, secure-storage, security, smartwatch. SDK: HarmonyOS SDK 6.1.0(23). URL: https://github.com/Explore-In-HMOS/how-to-implement-secure-storage-with-asset-store-kit

### how-to-implement-theme-aware-swipe-indicators
Theme-aware Swiper DevEco Studio codelab for Huawei Watch (HarmonyOS) switching light and dark mode with setColorMode.
Kits: ArkData. Topics: arkdata, dark-mode, deveco-studio, harmonyos-next, huawei-watch, smartwatch, swiper, theming. URL: https://github.com/Explore-In-HMOS/how-to-implement-theme-aware-swipe-indicators

### how-to-install-debug-hap-files
Setup guide for Huawei watches: enable developer options, connect DevEco Studio over Wi-Fi and install debug HAP files with HDC commands.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, developer-options, hap, harmonyos-next, hdc, huawei-watch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-install-debug-hap-files

### how-to-make-localization-manager
Localization and key-value storage DevEco Studio sample for Huawei Watch (HarmonyOS) with runtime language switching.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, key-value-store, localization, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-make-localization-manager

### how-to-monitor-device-storage
Device storage DevEco Studio codelab for Huawei Watch (HarmonyOS) reading free space, bundle stats and folder sizes.
Kits: CoreFileKit. Topics: core-file-kit, deveco-studio, digital-crown, file-system, harmonyos-next, huawei-watch, smartwatch, storage. SDK: HarmonyOS 6.0.1 (API 21). URL: https://github.com/Explore-In-HMOS/how-to-monitor-device-storage

### how-to-read-raw-file
Raw resource file codelab for HarmonyOS demonstrating bundled JSON and MP3 reading and file-length inspection. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, file-io, harmonyos-next, huawei-watch, json, resource-management, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-read-raw-file

### how-to-show-storage-statistics
Storage statistics DevEco Studio codelab for Huawei Watch (HarmonyOS) showing capacity, free space and app usage.
Kits: CoreFileKit. Topics: core-file-kit, deveco-studio, harmonyos-next, huawei-watch, smartwatch, storage, storage-statistics. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-show-storage-statistics

### how-to-store-and-retrieve-media-files
Media file sandbox DevEco Studio codelab for Huawei Watch (HarmonyOS) storing and deleting images, audio and video.
Kits: CoreFileKit. Topics: core-file-kit, deveco-studio, file-io, harmonyos-next, huawei-watch, media-files, sandbox, smartwatch. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-store-and-retrieve-media-files

### how-to-use-kv-store
Key-value storage codelab for HarmonyOS demonstrating data persistence and listeners for stored-value changes. Built with DevEco Studio.
Kits: ArkData. Topics: arkdata, deveco-studio, harmonyos-next, huawei-watch, key-value-store, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-kv-store

### how-to-use-timer-functionality
Habit timer DevEco Studio codelab for Huawei Watch (HarmonyOS) with daily tracking and session history.
Kits: ArkData, BackgroundTasksKit, NotificationKit. Topics: arkdata, deveco-studio, habit-tracker, harmonyos-next, huawei-watch, relational-database, smartwatch, timer. URL: https://github.com/Explore-In-HMOS/how-to-use-timer-functionality

## UI and Interaction (`ui-and-interaction`)

### how-to-add-rotating-verifier
Rotation-based verification UI DevEco Studio sample for Huawei Watch (HarmonyOS) with an interactive dial and success feedback.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, rotation, smartwatch, verification. SDK: HarmonyOS 6.0.0. URL: https://github.com/Explore-In-HMOS/how-to-add-rotating-verifier

### how-to-apply-text-typography
ArkUI typography DevEco Studio codelab for Huawei Watch (HarmonyOS) showing Text font sizes, weights and styles with live previews.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, text, typography. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-apply-text-typography

### how-to-audit-accessibility-state
Accessibility Kit DevEco Studio sample for Huawei Watch (HarmonyOS) inspecting touch-guide state, accessibility modes and extensions.
Kits: AccessibilityKit. Topics: accessibility, accessibility-kit, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-audit-accessibility-state

### how-to-build-3d-material-lighting
ArkGraphics3D DevEco Studio codelab for Huawei Watch (HarmonyOS) exploring PBR materials, lighting and textures on a watch dial.
Kits: ArkGraphics2D, ArkGraphics3D. Topics: 3d-graphics, arkgraphics3d, deveco-studio, harmonyos-next, huawei-watch, lighting, pbr, smartwatch. SDK: HarmonyOS SDK 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-build-3d-material-lighting

### how-to-build-3d-model-viewer
3D model viewer DevEco Studio sample for Huawei Watch (HarmonyOS) with built-in geometry, custom meshes and glTF models in ArkGraphics3D.
Kits: ArkGraphics3D. Topics: 3d-model-viewer, arkgraphics3d, deveco-studio, gltf, harmonyos-next, huawei-watch, shaders, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-3d-model-viewer

### how-to-build-3d-post-processing
3D post-processing DevEco Studio codelab for Huawei Watch (HarmonyOS) with a GLB viewer and live bloom, tone mapping and vignette.
Kits: ArkGraphics3D. Topics: 3d-graphics, arkgraphics3d, deveco-studio, gltf, harmonyos-next, huawei-watch, post-processing, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-3d-post-processing

### how-to-build-3d-scene-config
ArkGraphics3D scene DevEco Studio sample for Huawei Watch (HarmonyOS): load a glTF chess set, inspect nodes, set lights and cameras.
Kits: ArkGraphics3D. Topics: 3d-graphics, arkgraphics3d, deveco-studio, gltf, harmonyos-next, huawei-watch, scene-graph, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-3d-scene-config

### how-to-build-ability-lifecycle-context
Ability Kit DevEco Studio codelab for Huawei Watch (HarmonyOS) showing UIAbility lifecycle, context hierarchy and Worker context transfer.
Kits: core ArkUI/Ability kits only. Topics: concurrency, deveco-studio, harmonyos-next, huawei-watch, lifecycle, smartwatch, worker. URL: https://github.com/Explore-In-HMOS/how-to-build-ability-lifecycle-context

### how-to-build-animated-icon-factory
Animated icon DevEco Studio codelab for Huawei Watch (HarmonyOS) using drawable descriptors for adaptive layers and frame animation.
Kits: core ArkUI/Ability kits only. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, icons, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-animated-icon-factory

### how-to-build-animation-toolkit
ArkUI animation DevEco Studio reference for Huawei Watch (HarmonyOS): keyframes, motion paths, shared transitions and drawables.
Kits: core ArkUI/Ability kits only. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, keyframes, smartwatch, transitions. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-animation-toolkit

### how-to-build-app-lifecycle-hub
App lifecycle DevEco Studio dashboard for Huawei Watch (HarmonyOS) with EventHub, ApplicationContext and process/memory monitoring.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, event-driven, harmonyos-next, huawei-watch, lifecycle, smartwatch, system-monitoring. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-app-lifecycle-hub

### how-to-build-app-state-observer
App-state observation DevEco Studio codelab for Huawei Watch (HarmonyOS) with foreground/background callbacks and process-state APIs.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, harmonyos-next, huawei-watch, lifecycle, process-monitoring, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-app-state-observer

### how-to-build-arc-progress-dashboard
Arc-style dashboard DevEco Studio sample for Huawei Watch (HarmonyOS) with circular metrics, component observation and attribute updates.
Kits: core ArkUI/Ability kits only. Topics: dashboard, deveco-studio, harmonyos-next, huawei-watch, progress-ring, smartwatch. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-build-arc-progress-dashboard

### how-to-build-atomic-service-launcher
Atomic service launcher DevEco Studio codelab for Huawei Watch (HarmonyOS) with on-watch search, AtomicServiceWeb and phone migration.
Kits: core ArkUI/Ability kits only. Topics: atomic-services, cross-device, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS 6.0.1. URL: https://github.com/Explore-In-HMOS/how-to-build-atomic-service-launcher

### how-to-build-autofill-startup
Auto-startup check and shortcut visibility DevEco Studio sample for Huawei Watch (HarmonyOS) using autoStartupManager.
Kits: core ArkUI/Ability kits only. Topics: app-startup, deveco-studio, harmonyos-next, huawei-watch, shortcuts, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-autofill-startup

### how-to-build-biometric-auth-button
UserAuthIcon DevEco Studio sample for HarmonyOS wearables showing system authentication UI and protected mock health records.
Kits: core ArkUI/Ability kits only. Topics: authentication, biometrics, deveco-studio, harmonyos-next, huawei-watch, smartwatch, user-authentication. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-biometric-auth-button

### how-to-build-border-shape-style
Border styling DevEco Studio sample for Huawei Watch (HarmonyOS) with profile-card customization and reactive ArkUI state binding.
Kits: core ArkUI/Ability kits only. Topics: borders, deveco-studio, harmonyos-next, huawei-watch, mvvm, smartwatch, ui-styling. SDK: HarmonyOS SDK 6.0.0. URL: https://github.com/Explore-In-HMOS/how-to-build-border-shape-style

### how-to-build-buffered-stream-bench
ArkTS collections DevEco Studio codelab for Huawei Watch (HarmonyOS): Queue, Deque, Stack, ArrayList, HashSet, TreeMap and BitVector.
Kits: core ArkUI/Ability kits only. Topics: collections, data-structures, deveco-studio, harmonyos-next, huawei-watch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-buffered-stream-bench

### how-to-build-chip-segment-selector
ArkUI segment and chip filter DevEco Studio sample for Huawei Watch (HarmonyOS) with deep state observation and a fitness dashboard.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, filtering, harmonyos-next, huawei-watch, mvvm, smartwatch, state-management. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-chip-segment-selector

### how-to-build-component-event-tracker
ArkUI component event DevEco Studio codelab for Huawei Watch (HarmonyOS) with layout, scrolling and accessibility event logs.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, event-handling, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 6.0.1 (API 17 or later). URL: https://github.com/Explore-In-HMOS/how-to-build-component-event-tracker

### how-to-build-component-lifecycle-toolkit
ArkUI component lifecycle DevEco Studio codelab for Huawei Watch (HarmonyOS): page callbacks, reuse/recycling and two-way binding.
Kits: core ArkUI/Ability kits only. Topics: component-reuse, deveco-studio, harmonyos-next, huawei-watch, lifecycle, smartwatch, state-management. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-component-lifecycle-toolkit

### how-to-build-context-menu-editor
Context-menu quick-reply DevEco Studio sample for Huawei Watch (HarmonyOS) with ArkUI bindMenu, nested menus and message templates.
Kits: core ArkUI/Ability kits only. Topics: context-menu, deveco-studio, harmonyos-next, huawei-watch, mvvm, smartwatch, text-editor. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-context-menu-editor

### how-to-build-crash-recovery-guard
Crash recovery DevEco Studio codelab for Huawei Watch (HarmonyOS) with appRecovery, error observers and UIAbility checkpoints.
Kits: ArkData. Topics: crash-recovery, debugging, deveco-studio, error-handling, harmonyos-next, huawei-watch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-crash-recovery-guard

### how-to-build-cross-device-continuation
Cross-device continuation DevEco Studio codelab for Huawei Watch (HarmonyOS) using continueManager and route-state handoff.
Kits: core ArkUI/Ability kits only. Topics: continuation, cross-device, deveco-studio, harmonyos-next, huawei-watch, smartwatch, state-management. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-cross-device-continuation

### how-to-build-custom-emoji-keyboard
Custom emoji keyboard DevEco Studio sample for Huawei Watch (HarmonyOS) using ArkUI customKeyboard and a scrolling emoji grid.
Kits: core ArkUI/Ability kits only. Topics: custom-keyboard, deveco-studio, emoji, harmonyos-next, huawei-watch, smartwatch, unicode. URL: https://github.com/Explore-In-HMOS/how-to-build-custom-emoji-keyboard

### how-to-build-custom-event-gesture
ArkUI event and gesture routing DevEco Studio demo for Huawei Watch (HarmonyOS) with custom interception and exclusive gestures.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, event-handling, gesture-recognition, harmonyos-next, huawei-watch, smartwatch, touch-events. SDK: HarmonyOS SDK 6.1.1. URL: https://github.com/Explore-In-HMOS/how-to-build-custom-event-gesture

### how-to-build-custom-node-renderer
Custom node rendering DevEco Studio codelab for Huawei Watch (HarmonyOS) using BuilderNode and NodeAdapter for watch-face tiles.
Kits: core ArkUI/Ability kits only. Topics: custom-rendering, deveco-studio, harmonyos-next, huawei-watch, node-adapter, smartwatch, watch-face. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-custom-node-renderer

### how-to-build-data-prefetch-pipeline
List prefetching DevEco Studio sample for Huawei Watch (HarmonyOS) using BasicPrefetcher and LazyForEach with a mock news service.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, infinite-scroll, lazy-loading, prefetching, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-data-prefetch-pipeline

### how-to-build-dialog-patterns
Dialog pattern DevEco Studio codelab for Huawei Watch (HarmonyOS) comparing CustomDialog, DialogV2, sheets and popovers.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, dialogs, harmonyos-next, huawei-watch, popup, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-dialog-patterns

### how-to-build-dialog-system-config
Settings confirmation DevEco Studio sample for Huawei Watch (HarmonyOS) with data-driven lists, promptAction dialogs and color modes.
Kits: core ArkUI/Ability kits only. Topics: dark-mode, deveco-studio, dialogs, harmonyos-next, huawei-watch, settings, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-dialog-system-config

### how-to-build-display-test
UiTest DevEco Studio sample for Huawei Watch (HarmonyOS) covering window resizing, mouse buttons, match patterns and rotation.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, test-automation, test-kit, ui-testing. URL: https://github.com/Explore-In-HMOS/how-to-build-display-test

### how-to-build-dynamic-sync-cursor
Music remote UI DevEco Studio codelab for Huawei Watch (HarmonyOS) with frame-synced animations and a circular seek ring.
Kits: InputKit. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, media-controls, smartwatch, swiper. SDK: HarmonyOS SDK (Latest Wearable API). URL: https://github.com/Explore-In-HMOS/how-to-build-dynamic-sync-cursor

### how-to-build-flex-layout
ArkUI Flex layout DevEco Studio codelab for Huawei Watch (HarmonyOS) showing growth ratios, shrinking and wrapping on round screens.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, flexbox, harmonyos-next, huawei-watch, responsive-layout, smartwatch. SDK: HarmonyOS SDK 5.1.0(18)+, API 23 and below. URL: https://github.com/Explore-In-HMOS/how-to-build-flex-layout

### how-to-build-focus-accessibility
Accessible HarmonyOS watch UI DevEco Studio codelab with digital crown navigation, programmatic focus and accessibility actions.
Kits: core ArkUI/Ability kits only. Topics: accessibility, deveco-studio, digital-crown, focus-management, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 6.0.1 (API 20). URL: https://github.com/Explore-In-HMOS/how-to-build-focus-accessibility

### how-to-build-gesture-drill-board
ArkUI gesture drill DevEco Studio sample for Huawei Watch (HarmonyOS) with pinch and drag stations, touch routing and frame-rate controls.
Kits: ArkData. Topics: deveco-studio, gesture-recognition, harmonyos-next, huawei-watch, smartwatch, touch-events. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-gesture-drill-board

### how-to-build-grid-sort-list
Drag-sortable grid DevEco Studio codelab for Huawei Watch (HarmonyOS) using Grid editMode, LazyForEach and custom drag previews.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, drag-and-drop, grid-layout, harmonyos-next, huawei-watch, lazy-loading, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-grid-sort-list

### how-to-build-insight-intent
InsightIntent DevEco Studio codelab for Huawei Watch (HarmonyOS) linking shortcuts to Entry, Function, Link and Page intents.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, insight-intent, intents, shortcuts, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-insight-intent

### how-to-build-intent-driven-actions
Intent-driven action DevEco Studio sample for Huawei Watch (HarmonyOS) with mock workout actions and foreground UI launch.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, insight-intent, intents, smartwatch. SDK: HarmonyOS Stage Model, InsightIntent. URL: https://github.com/Explore-In-HMOS/how-to-build-intent-driven-actions

### how-to-build-js-form-controls
Fitness form controls DevEco Studio sample for Huawei Watch (HarmonyOS) in ArkTS and JS UI: time picker, rating, search and toggles.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, forms, harmonyos-next, huawei-watch, mvvm, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-js-form-controls

### how-to-build-keyboard-switcher
IME Kit DevEco Studio sample for Huawei Watch (HarmonyOS) that lists and switches input methods and controls keyboard visibility.
Kits: IMEKit. Topics: deveco-studio, harmonyos-next, huawei-watch, ime-kit, input-method, keyboard, smartwatch. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-build-keyboard-switcher

### how-to-build-layout-sizing-position
ArkUI layout debugging DevEco Studio sample for Huawei Watch (HarmonyOS) with bounding boxes, sizing, offsets and safe areas.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, harmonyos-next, huawei-watch, safe-area, smartwatch. SDK: | ArkUI (HarmonyOS UI) |. URL: https://github.com/Explore-In-HMOS/how-to-build-layout-sizing-position

### how-to-build-lifecycle-monitor
UIAbility lifecycle monitor DevEco Studio sample for Huawei Watch (HarmonyOS) with diagnostic overlays and AbilityStage observers.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, harmonyos-next, huawei-watch, lifecycle, logging, smartwatch. SDK: HarmonyOS Stage Model, Ability lifecycle callbacks, Application state observer. URL: https://github.com/Explore-In-HMOS/how-to-build-lifecycle-monitor

### how-to-build-loading-confirm-dialog
ArkUI dialog DevEco Studio codelab for Huawei Watch (HarmonyOS) comparing confirmation, loading and tips dialogs with DialogV2.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, dialogs, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-loading-confirm-dialog

### how-to-build-mission-task-switcher
Typography and color-space DevEco Studio bench for Huawei Watch (HarmonyOS) with variable fonts, glyph paths and DCI-P3 switching.
Kits: ArkGraphics2D. Topics: arkgraphics2d, color-management, deveco-studio, harmonyos-next, huawei-watch, smartwatch, typography, variable-fonts. SDK: HarmonyOS SDK 6.0.2(22), compatible with 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-mission-task-switcher

### how-to-build-modifier-toolkit
Live theme engine for Huawei Watch (HarmonyOS) using ArkUI attribute, content, drawing, gesture and symbol modifiers. Built with DevEco Studio.
Kits: ArkGraphics2D. Topics: deveco-studio, harmonyos-next, huawei-watch, modifiers, smartwatch, theming. URL: https://github.com/Explore-In-HMOS/how-to-build-modifier-toolkit

### how-to-build-multilingual-watch
Localized watch-face DevEco Studio sample for HarmonyOS with language switching and date, time, number and currency formats.
Kits: LocalizationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, internationalization, localization, rtl, smartwatch, watch-face. URL: https://github.com/Explore-In-HMOS/how-to-build-multilingual-watch

### how-to-build-overlay-dialog
Resource overlay DevEco Studio codelab for Huawei Watch (HarmonyOS) where an HSP overlay module replaces brand colors and strings.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, resource-overlays, smartwatch, theming. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-overlay-dialog

### how-to-build-picker-dialogs
Picker and dialog DevEco Studio codelab for Huawei Watch (HarmonyOS) with calendar, time and text selection via ComponentV2.
Kits: core ArkUI/Ability kits only. Topics: date-picker, deveco-studio, dialogs, harmonyos-next, huawei-watch, smartwatch, state-management. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-picker-dialogs

### how-to-build-popup-tooltip
Popup and tooltip DevEco Studio library for Huawei Watch (HarmonyOS) with anchored bubbles, action buttons and long-press tooltips.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, popup, smartwatch, tooltip, ui-components. SDK: HarmonyOS SDK 5.1.0(21). URL: https://github.com/Explore-In-HMOS/how-to-build-popup-tooltip

### how-to-build-queue-scrollboard
Scrolling queue DevEco Studio codelab for Huawei Watch (HarmonyOS) using Grid, List and Scroll with animated item removal.
Kits: CryptoArchitectureKit. Topics: deveco-studio, grid-layout, harmonyos-next, huawei-watch, lists, scrolling, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-queue-scrollboard

### how-to-build-quick-reply-input-deck
Quick-reply input DevEco Studio sample for Huawei Watch (HarmonyOS) combining PatternLock, styled text and Canvas drawing.
Kits: ArkGraphics2D. Topics: custom-input, deveco-studio, harmonyos-next, huawei-watch, pattern-lock, rich-text, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-build-quick-reply-input-deck

### how-to-build-render-graphics-pipeline
Watch-face rendering DevEco Studio pipeline for HarmonyOS with circular viewport fitting, SVG layers and Matrix4 transforms.
Kits: core ArkUI/Ability kits only. Topics: custom-rendering, deveco-studio, graphics, harmonyos-next, huawei-watch, smartwatch, svg, watch-face. SDK: HarmonyOS SDK 6.1.1.125. URL: https://github.com/Explore-In-HMOS/how-to-build-render-graphics-pipeline

### how-to-build-responsive-round-layout
Responsive layout DevEco Studio codelab for Huawei Watch (HarmonyOS) adapting content to round and square screens.
Kits: core ArkUI/Ability kits only. Topics: adaptive-ui, custom-layout, deveco-studio, harmonyos-next, huawei-watch, responsive-layout, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-responsive-round-layout

### how-to-build-reverse-list
Reverse chat-style list DevEco Studio codelab for Huawei Watch (HarmonyOS) with crown scrolling and jump-to-latest controls.
Kits: core ArkUI/Ability kits only. Topics: chat-ui, deveco-studio, digital-crown, harmonyos-next, huawei-watch, lists, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-reverse-list

### how-to-build-scroll-filter-list
Contact-list DevEco Studio codelab for Huawei Watch (HarmonyOS) with arc alphabet indexing, recent items and multi-selection.
Kits: core ArkUI/Ability kits only. Topics: alphabet-indexer, contacts, deveco-studio, harmonyos-next, huawei-watch, lists, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-scroll-filter-list

### how-to-build-security-buttons
PasteButton DevEco Studio codelab for Huawei Watch (HarmonyOS) showing temporary clipboard authorization and paste callbacks.
Kits: core ArkUI/Ability kits only. Topics: clipboard, deveco-studio, harmonyos-next, huawei-watch, permissions, security-components, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-security-buttons

### how-to-build-split-layout-suite
ArkUI split-layout DevEco Studio codelab for Huawei Watch (HarmonyOS) with ColumnSplit, RowSplit and SideBarContainer demos.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, responsive-layout, sidebar, smartwatch, split-layout. SDK: HarmonyOS SDK 5.1.0(18)+. URL: https://github.com/Explore-In-HMOS/how-to-build-split-layout-suite

### how-to-build-startup-recovery-board
App Startup DevEco Studio codelab for Huawei Watch (HarmonyOS) showing task dependencies and per-task startup timing.
Kits: core ArkUI/Ability kits only. Topics: app-startup, deveco-studio, harmonyos-next, huawei-watch, performance, smartwatch, task-scheduling. SDK: HarmonyOS SDK 6.0.1(21), App Startup framework. URL: https://github.com/Explore-In-HMOS/how-to-build-startup-recovery-board

### how-to-build-swipe-to-refresh
Pull-to-refresh sample for Huawei Watch (HarmonyOS) using ArkUI Refresh and List components with mock messages. Built with DevEco Studio.
Kits: CryptoArchitectureKit. Topics: deveco-studio, harmonyos-next, huawei-watch, lists, pull-to-refresh, smartwatch. SDK: HarmonyOS SDK 5.1.0(21). URL: https://github.com/Explore-In-HMOS/how-to-build-swipe-to-refresh

### how-to-build-system-callback
Hardware diagnostics DevEco Studio sample for Huawei Watch (HarmonyOS) with CPU, memory and thermal data plus UART access.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, diagnostics, harmonyos-next, huawei-watch, serial-port, smartwatch, system-monitoring, uart. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-system-callback

### how-to-build-system-event-monitor
System event monitor DevEco Studio sample for Huawei Watch (HarmonyOS): battery, screen, timezone and connectivity events.
Kits: core ArkUI/Ability kits only. Topics: basic-services-kit, deveco-studio, event-driven, harmonyos-next, huawei-watch, smartwatch, system-monitoring. SDK: HarmonyOS SDK 6.0.1, BasicServicesKit / `commonEventManager`. URL: https://github.com/Explore-In-HMOS/how-to-build-system-event-monitor

### how-to-build-system-monitor
System health DevEco Studio dashboard for Huawei Watch (HarmonyOS) using systemLoad levels and distributed account status.
Kits: core ArkUI/Ability kits only. Topics: caching, deveco-studio, diagnostics, harmonyos-next, huawei-watch, smartwatch, system-monitoring. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-build-system-monitor

### how-to-build-theme-dark-mode
Light/dark theme DevEco Studio sample for Huawei Watch (HarmonyOS) with a pure-black AMOLED palette and privacy masking.
Kits: core ArkUI/Ability kits only. Topics: amoled, dark-mode, deveco-studio, harmonyos-next, huawei-watch, smartwatch, theming. SDK: HarmonyOS SDK (API 20+). URL: https://github.com/Explore-In-HMOS/how-to-build-theme-dark-mode

### how-to-build-touch-event-handler
Touch interaction DevEco Studio lab for Huawei Watch (HarmonyOS) covering tap callbacks, hit testing and target expansion.
Kits: CryptoArchitectureKit. Topics: deveco-studio, harmonyos-next, hit-testing, huawei-watch, smartwatch, touch-events. SDK: HarmonyOS SDK 6.0.1 (21). URL: https://github.com/Explore-In-HMOS/how-to-build-touch-event-handler

### how-to-build-touch-gesture-lab
Gesture DevEco Studio examples for Huawei Watch (HarmonyOS): tap, long press, pan, pinch, rotation, swipe and combinations.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, gesture-recognition, harmonyos-next, huawei-watch, multitouch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-build-touch-gesture-lab

### how-to-build-touch-pointer-handler
Multi-touch DevEco Studio codelab for Huawei Watch (HarmonyOS) with two-finger actions for touch protection and media control.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, multitouch, smartwatch, touch-events. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-touch-pointer-handler

### how-to-build-trace-inspector
Trace inspection DevEco Studio codelab for Huawei Watch (HarmonyOS) covering performance bottlenecks, debugging and CPU/thread activity analysis.
Kits: core ArkUI/Ability kits only. Topics: debugging, deveco-studio, harmonyos-next, huawei-watch, performance-analysis, profiling, smartwatch, tracing. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-trace-inspector

### how-to-build-typed-collections
ArkTS Sendable collections DevEco Studio codelab for Huawei Watch (HarmonyOS) shared across TaskPool workers.
Kits: core ArkUI/Ability kits only. Topics: collections, concurrency, data-structures, deveco-studio, harmonyos-next, huawei-watch, smartwatch, taskpool. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-typed-collections

### how-to-build-typed-int-arrays
Typed integer array DevEco Studio codelab for Huawei Watch (HarmonyOS) with shared buffers, DataView endianness and encoding.
Kits: core ArkUI/Ability kits only. Topics: binary-data, data-structures, deveco-studio, encoding, harmonyos-next, huawei-watch, smartwatch, typed-arrays. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-build-typed-int-arrays

### how-to-build-typography-showcase
ArkGraphics2D typography sample for Huawei Watch (HarmonyOS) using Font, TextBlob, Typeface and paragraph layout APIs. Built with DevEco Studio.
Kits: ArkGraphics2D. Topics: arkgraphics2d, deveco-studio, harmonyos-next, huawei-watch, smartwatch, text-rendering, typography. SDK: HarmonyOS SDK 6.0.1 (API 21). URL: https://github.com/Explore-In-HMOS/how-to-build-typography-showcase

### how-to-build-ui-automation
UI automation DevEco Studio codelab for Huawei Watch (HarmonyOS) with navigation assertions, screenshots and gesture tests.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, screenshots, smartwatch, test-automation, ui-testing. SDK: HarmonyOS SDK 6.0.1 (API 21). URL: https://github.com/Explore-In-HMOS/how-to-build-ui-automation

### how-to-build-ui-test-suite
Test suite DevEco Studio sample for Huawei Watch (HarmonyOS) using Test Kit Driver and UIEventObserver for UI and logic tests.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, integration-testing, smartwatch, test-kit, ui-testing, unit-testing. URL: https://github.com/Explore-In-HMOS/how-to-build-ui-test-suite

### how-to-build-visibility-render-control
Visibility-aware rendering DevEco Studio codelab for Huawei Watch (HarmonyOS) with RenderNode drawing and safe-area clipping.
Kits: core ArkUI/Ability kits only. Topics: clipping, custom-rendering, deveco-studio, harmonyos-next, huawei-watch, performance, smartwatch. SDK: HarmonyOS SDK 6.0.1 (API 21). URL: https://github.com/Explore-In-HMOS/how-to-build-visibility-render-control

### how-to-build-visual-effects-pipeline
ArkGraphics2D image-effects DevEco Studio codelab for Huawei Watch (HarmonyOS) with shaders, color matrices and glows.
Kits: ArkGraphics2D. Topics: arkgraphics2d, deveco-studio, harmonyos-next, huawei-watch, image-processing, shaders, smartwatch, visual-effects. URL: https://github.com/Explore-In-HMOS/how-to-build-visual-effects-pipeline

### how-to-build-watch-face-painter
Analog watch-face DevEco Studio codelab for HarmonyOS using ArkGraphics2D Canvas, brushes and paths for dials and hands.
Kits: ArkGraphics2D. Topics: animation, arkgraphics2d, canvas, deveco-studio, harmonyos-next, huawei-watch, smartwatch, watch-face. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-build-watch-face-painter

### how-to-control3d-models-with-arkgraphics3d
ArkGraphics3D model control DevEco Studio codelab for HarmonyOS demonstrating glTF/GLB scene loading, object rotation, movement and animation control.
Kits: ArkGraphics3D. Topics: 3d-graphics, animation, arkgraphics3d, deveco-studio, gltf, harmonyos-next, huawei-watch, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-control3d-models-with-arkgraphics3d

### how-to-create-arctext
Native C++ arc-text DevEco Studio component for HarmonyOS wearables using ArkUI Native Node and native drawing APIs.
Kits: core ArkUI/Ability kits only. Topics: cpp, curved-text, deveco-studio, harmonyos-next, huawei-watch, native-development, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-create-arctext

### how-to-create-curved-text
Curved-text DevEco Studio component for Huawei Watch (HarmonyOS) using ArkUI Canvas transforms along circular paths.
Kits: core ArkUI/Ability kits only. Topics: canvas, curved-text, deveco-studio, harmonyos-next, huawei-watch, smartwatch, ui-components. URL: https://github.com/Explore-In-HMOS/how-to-create-curved-text

### how-to-create-pin-input
Four-digit PIN input DevEco Studio component for HarmonyOS with code boxes backed by a single hidden TextInput.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, forms, harmonyos-next, huawei-watch, pin-input, smartwatch, ui-components. URL: https://github.com/Explore-In-HMOS/how-to-create-pin-input

### how-to-create-purchase-with-iap
IAP Kit purchase-flow DevEco Studio codelab for HarmonyOS demonstrating purchase requests, transaction result handling and application state updates.
Kits: IAPKit. Topics: deveco-studio, harmonyos-next, huawei-watch, iap-kit, in-app-purchase, payments, smartwatch. SDK: HarmonyOS 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-create-purchase-with-iap

### how-to-draw-graphics
ArkUI graphics DevEco Studio codelab for HarmonyOS with circles, ellipses, lines, paths, polygons and polylines.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, shapes, smartwatch, vector-graphics. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-draw-graphics

### how-to-handle-rapid-input
Rapid input DevEco Studio codelab for Huawei Watch (HarmonyOS) using debounce, throttle and re-entrancy guards.
Kits: ArkData. Topics: crash-prevention, debounce, deveco-studio, digital-crown, error-manager, harmonyos-next, huawei-watch, input-handling, smartwatch, throttle. SDK: HarmonyOS Stage Model. URL: https://github.com/Explore-In-HMOS/how-to-handle-rapid-input

### how-to-implement-logging-in-c
Native HiLog DevEco Studio codelab for Huawei Watch (HarmonyOS) logging from C++ with OH_LOG macros, privacy specifiers and Node-API calls from ArkTS.
Kits: core ArkUI/Ability kits only. Topics: cpp, deveco-studio, harmonyos-next, hilog, huawei-watch, logging, napi, ndk, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-implement-logging-in-c

### how-to-implement-swipe-to-refresh-in-arkts-wearable-apps
Pull-to-refresh list DevEco Studio sample for Huawei Watch (HarmonyOS) with a custom header and load-more footer.
Kits: CryptoArchitectureKit. Topics: deveco-studio, harmonyos-next, huawei-watch, lists, mvvm, pull-to-refresh, smartwatch. SDK: HarmonyOS SDK 6.1.0(23). URL: https://github.com/Explore-In-HMOS/how-to-implement-swipe-to-refresh-in-arkts-wearable-apps

### how-to-make-button-popup
Button popup codelab for HarmonyOS demonstrating category and amount input followed by a confirmation popup. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, forms, harmonyos-next, huawei-watch, popup, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-make-button-popup

### how-to-make-counter-crown
Digital crown counter DevEco Studio sample for Huawei Watch (HarmonyOS) using onDigitalCrown events in ArkUI.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, digital-crown, harmonyos-next, huawei-watch, input-events, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-make-counter-crown

### how-to-make-draggable-masonry-grid
Draggable image grid DevEco Studio codelab for Huawei Watch (HarmonyOS) with Grid and WaterFlow layouts.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, drag-and-drop, grid-layout, harmonyos-next, huawei-watch, masonry-layout, smartwatch. SDK: HarmonyOS SDK (Developer Preview). URL: https://github.com/Explore-In-HMOS/how-to-make-draggable-masonry-grid

### how-to-make-light-bulb-game
Light-bulb memory game DevEco Studio sample for Huawei Watch (HarmonyOS) with random prompts and score tracking.
Kits: CryptoArchitectureKit. Topics: deveco-studio, game, harmonyos-next, huawei-watch, memory-game, smartwatch. SDK: HarmonyOS SDK. URL: https://github.com/Explore-In-HMOS/how-to-make-light-bulb-game

### how-to-make-timed-random-number
Timed passcode DevEco Studio demo for Huawei Watch (HarmonyOS) showing a one-time code refreshed every 30 seconds.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, one-time-password, random-number-generator, smartwatch, timer. URL: https://github.com/Explore-In-HMOS/how-to-make-timed-random-number

### how-to-make-transportation-app
Transportation UI DevEco Studio sample for HarmonyOS with driver, vehicle, ride and payment-method views.
Kits: LocalizationKit. Topics: deveco-studio, harmonyos-next, huawei-watch, localization, smartwatch, transportation. SDK: HarmonyOS SDK 5.0.0(12). URL: https://github.com/Explore-In-HMOS/how-to-make-transportation-app

### how-to-measure-swipe-speed
Swipe velocity DevEco Studio sample for Huawei Watch (HarmonyOS) using PanGesture, a circular gauge and statistics.
Kits: core ArkUI/Ability kits only. Topics: data-visualization, deveco-studio, gesture-recognition, harmonyos-next, huawei-watch, smartwatch, swipe. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-measure-swipe-speed

### how-to-monitor-system-informations
Device information DevEco Studio codelab for Huawei Watch (HarmonyOS) covering battery status, power APIs, running locks and thermal monitoring.
Kits: core ArkUI/Ability kits only. Topics: battery, deveco-studio, device-info, harmonyos-next, huawei-watch, power-management, smartwatch, thermal-monitoring. SDK: HarmonyOS 6.0.0 Beta3. URL: https://github.com/Explore-In-HMOS/how-to-monitor-system-informations

### how-to-properly-implement-scroll-components
Scroll layout DevEco Studio codelab for Huawei Watch (HarmonyOS) with correct heights and round-screen safe padding.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, layout, mvvm, round-screen, scroll, smartwatch. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-properly-implement-scroll-components

### how-to-search-item
Item search codelab for HarmonyOS demonstrating a search box and matching-item results in an ArkTS interface. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, search, smartwatch, ui-components. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-search-item

### how-to-show-snackbar
Snackbar DevEco Studio codelab for Huawei Watch (HarmonyOS) with showToast and a custom snackbar with an action button.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, smartwatch, snackbar, toast, ui-components. SDK: HarmonyOS SDK 6.0.1(21). URL: https://github.com/Explore-In-HMOS/how-to-show-snackbar

### how-to-use-advanced-typing
Advanced TypeScript typing DevEco Studio reference in a HarmonyOS watch project: branded, conditional and mapped types.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, domain-modeling, harmonyos-next, huawei-watch, smartwatch, type-safety. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-advanced-typing

### how-to-use-animation
Introductory ArkUI animation codelab for HarmonyOS demonstrating animation APIs and interactive UI transitions in ArkTS. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: animation, deveco-studio, harmonyos-next, huawei-watch, smartwatch, transitions. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-animation

### how-to-use-arc-swiper
ArcSwiper DevEco Studio codelab for Huawei Watch (HarmonyOS) with circular-screen carousels, swipe animations, gesture control and arc indicators.
Kits: core ArkUI/Ability kits only. Topics: arc-swiper, carousel, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-arc-swiper

### how-to-use-authentication-kit
Authentication Kit sample for Huawei Watch (HarmonyOS) demonstrating system PIN verification in an ArkTS application. Built with DevEco Studio.
Kits: CryptoArchitectureKit, UserAuthenticationKit. Topics: authentication, authentication-kit, deveco-studio, harmonyos-next, huawei-watch, pin, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-use-authentication-kit

### how-to-use-contact-kit-to-create-contact-group
Contact Kit codelab for HarmonyOS demonstrating contact creation, editing and deletion plus contact-group organization. Built with DevEco Studio.
Kits: ContactsKit. Topics: contact-kit, contacts, crud, deveco-studio, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-contact-kit-to-create-contact-group

### how-to-use-device-security-kit
Device Security Kit codelab for HarmonyOS demonstrating local system integrity checks through checkSysIntegrityOnLocal. Built with DevEco Studio.
Kits: DeviceSecurityKit. Topics: deveco-studio, device-security, device-security-kit, harmonyos-next, huawei-watch, smartwatch, system-integrity. URL: https://github.com/Explore-In-HMOS/how-to-use-device-security-kit

### how-to-use-digital-crown
Digital crown DevEco Studio codelab for Huawei Watch (HarmonyOS) driving TextPicker and Slider controls by rotation.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, digital-crown, harmonyos-next, huawei-watch, input-events, smartwatch, ui-components. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-digital-crown

### how-to-use-display
Display API DevEco Studio codelab for Huawei Watch (HarmonyOS): resolution, orientation, refresh rate and brightness.
Kits: core ArkUI/Ability kits only. Topics: always-on-display, brightness, deveco-studio, display, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-display

### how-to-use-drag-and-drop
Drag-and-drop sample for Huawei Watch (HarmonyOS) using dragController, a custom drag preview and a compact drop target. Built with DevEco Studio.
Kits: ArkData. Topics: deveco-studio, drag-and-drop, harmonyos-next, huawei-watch, smartwatch, ui-components. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-drag-and-drop

### how-to-use-HdsListItemCard
HdsListItemCard DevEco Studio examples for Huawei Watch (HarmonyOS) showing wearable list-card configurations in ArkTS.
Kits: UIDesignKit. Topics: deveco-studio, harmonyos-next, hdslistitemcard, huawei-watch, smartwatch, ui-components, ui-design-kit. SDK: HarmonyOS SDK 6.0.0(20). URL: https://github.com/Explore-In-HMOS/how-to-use-HdsListItemCard

### how-to-use-mcchart
Chart codelab for Huawei Watch (HarmonyOS) drawing a line chart with the McCharts (@mcui/mccharts) third-party library. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: charts, data-visualization, deveco-studio, harmonyos-next, huawei-watch, mccharts, ohpm, smartwatch. SDK: HarmonyOS SDK 6.1.1(24). URL: https://github.com/Explore-In-HMOS/how-to-use-mcchart

### how-to-use-performance-analysis-kit
Performance Analysis Kit DevEco Studio starter for Huawei Watch (HarmonyOS) showing CPU inspection APIs.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, performance-analysis, profiling, smartwatch, system-monitoring. SDK: HarmonyOS 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-performance-analysis-kit

### how-to-use-progress
ArkUI Progress component codelab for HarmonyOS demonstrating configurable progress bars and interactive progress updates. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, progress-bar, smartwatch, ui-components. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-progress

### how-to-use-resources-and-json
Resource management DevEco Studio codelab for HarmonyOS reading string/color resources and raw JSON files.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, json, localization, resource-management, smartwatch. URL: https://github.com/Explore-In-HMOS/how-to-use-resources-and-json

### how-to-use-rich-text-editor
Rich-text note editor DevEco Studio sample for Huawei Watch (HarmonyOS) with drawing tools and round layouts.
Kits: core ArkUI/Ability kits only. Topics: canvas, deveco-studio, harmonyos-next, huawei-watch, notes, rich-text-editor, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-rich-text-editor

### how-to-use-ring-scalering
Countdown timer codelab for Huawei Watch (HarmonyOS) comparing RingProgress and ScaleRingProgress visual feedback. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: countdown, deveco-studio, harmonyos-next, huawei-watch, progress-ring, smartwatch. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-ring-scalering

### how-to-use-smart-gestures
Smart gestures DevEco Studio codelab for Huawei Watch (HarmonyOS) moving focus between buttons with gestures.
Kits: core ArkUI/Ability kits only. Topics: accessibility, deveco-studio, focus, gestures, harmonyos-next, huawei-watch, smartwatch. SDK: HarmonyOS SDK 6.1.0(23). URL: https://github.com/Explore-In-HMOS/how-to-use-smart-gestures

### how-to-use-stack
ArkUI Stack DevEco Studio codelab for Huawei Watch (HarmonyOS) built as a BMI calculator with height/weight input and standard BMI category results.
Kits: core ArkUI/Ability kits only. Topics: bmi-calculator, deveco-studio, harmonyos-next, huawei-watch, smartwatch, stack-layout. SDK: HarmonyOS SDK 5.0.0(12). URL: https://github.com/Explore-In-HMOS/how-to-use-stack

### how-to-use-theme
HarmonyOS watch theming DevEco Studio sample with light/dark switching, color palettes and WithTheme.
Kits: core ArkUI/Ability kits only. Topics: dark-mode, deveco-studio, harmonyos-next, huawei-watch, smartwatch, theming. SDK: HarmonyOS SDK "6.0.1(21)". URL: https://github.com/Explore-In-HMOS/how-to-use-theme

### how-to-use-uiability-lifecycle
UIAbility lifecycle DevEco Studio codelab for HarmonyOS displaying live creation/destruction and state-transition logs with on-demand refresh.
Kits: core ArkUI/Ability kits only. Topics: deveco-studio, harmonyos-next, huawei-watch, lifecycle, logging, smartwatch. SDK: HarmonyOS SDK 5.0.2(14). URL: https://github.com/Explore-In-HMOS/how-to-use-uiability-lifecycle

### how-to-use-vchart
VChart visualization sample for HarmonyOS with examples of multiple chart types using the VisActor Harmony charting package. Built with DevEco Studio.
Kits: core ArkUI/Ability kits only. Topics: charts, data-visualization, deveco-studio, harmonyos-next, huawei-watch, smartwatch, vchart, visactor. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-vchart

### how-to-use-watch-ui-components
ArkUI wearable components DevEco Studio showcase for HarmonyOS: ArcButton, ArcSlider, ArcList and ArcSwiper.
Kits: core ArkUI/Ability kits only. Topics: arc-list, arc-swiper, deveco-studio, harmonyos-next, huawei-watch, smartwatch, ui-components. SDK: HarmonyOS SDK 5.1.0(18). URL: https://github.com/Explore-In-HMOS/how-to-use-watch-ui-components

### how-to-use-weather-kit
Weather UI DevEco Studio components for round HarmonyOS watch screens with ArcList forecast and detail cards.
Kits: core ArkUI/Ability kits only. Topics: arc-list, deveco-studio, harmonyos-next, huawei-watch, smartwatch, ui-components, weather. URL: https://github.com/Explore-In-HMOS/how-to-use-weather-kit
