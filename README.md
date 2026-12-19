# FaceAttend — Face ID Attendance App

FaceAttend is a kiosk-mode attendance application developed using Flutter and Dart. A tablet is placed at the branch entrance: employees simply look at the camera, and the app recognizes their face, checks that it is a live person (not a photo or video), and records arrival and departure on the server. Face recognition runs fully on the device — only face vectors (embeddings) are sent to the backend.

# 📌 Features:

Kiosk Mode: Branch login once with login/password and device ID — after that the tablet works as a self-service attendance terminal.

Face Recognition: Face detection with Google ML Kit and face embeddings with a TensorFlow Lite model (MobileFaceNet), matched on the server.

Liveness Detection: Blink check plus a passive anti-spoofing model (MiniFASNet) that rejects photos and videos shown from another phone — no extra actions required from the user.

Face Enrollment: Employees are registered in the app in 3 poses (front, left, right) with quality checks: lighting, sharpness, face position and single-person tracking.

Re-registration Control: The "Employees" section appears only when there are new employees or the admin allows someone to re-register their face.

Check-in Modes: Fast mode (one front photo) or extended mode (front + left + right) for higher accuracy — switchable in settings.

Arrival & Departure: First recognition of the day is saved as arrival, the next one as departure; daily statistics on the main screen.

Performance: Frame throttling and image processing in a background isolate — the UI stays smooth on budget tablets.

Network Detection: Online/offline status with clear messages; attendance works only online, so data on the server is always consistent.

In-app Logs: Built-in log screen (requests, errors, camera pipeline) for diagnosing issues directly on the branch device.

Adaptive UI: Layout scales to the screen size — phones, 8–11" tablets, portrait and landscape.

# 🛠 Technologies:

Flutter & Dart: Core development technologies.

Bloc (+ bloc_concurrency): State management with event-driven flows and frame dropping for the camera stream.

Freezed & json_serializable: Immutable models, states and events, type-safe JSON.

GetIt: Dependency injection.

Dio: REST API integration and error handling.

Camera: Live image stream from the front camera.

Google ML Kit Face Detection: Face detection, landmarks, head pose and eye-open probability.

TensorFlow Lite: On-device face embeddings (MobileFaceNet) and anti-spoofing (MiniFASNet).

Isolates: Heavy image processing and model inference off the UI thread.

Connectivity Plus & Shared Preferences: Network status, device ID and settings storage.

Talker: Logging of HTTP requests, errors and app events.


#
<p float="left">
  <img src="images/screenshot_1.png" width="180"/>
  <img src="images/screenshot_2.png" width="180"/>
  <img src="images/screenshot_3.png" width="180"/>
  <img src="images/screenshot_4.png" width="180"/>
  <img src="images/screenshot_5.png" width="180"/>
  <img src="images/screenshot_6.png" width="180"/>
</p>


<hr style="border: 2px solid black;">

Author: [Hasanov Jahongir]

Contact: [jahonh959@gmail.com]
