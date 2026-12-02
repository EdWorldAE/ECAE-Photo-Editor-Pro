# ECAE-Photo-Editor-Pro
Advanced Android photo editor featuring mathematical image processing, interactive canvas transformations, Liquify, mesh deformation, perspective correction, layer editing, and precision pixel manipulation. Developed by ECAE Game Studios. Proprietary freeware.

ECAE Photo Editor Pro

Create. Refine. Transform. Beyond Pixels.

<p align="center">
  <img src="https://img.shields.io/badge/version-0.6.0-blue" alt="Version">
  <img src="https://img.shields.io/badge/platform-Android-green" alt="Platform">
  <img src="https://img.shields.io/badge/Android-10%2B-green" alt="Android">
  <img src="https://img.shields.io/badge/license-Proprietary%20Freeware-orange" alt="License">
  <img src="https://img.shields.io/badge/price-Free-brightgreen" alt="Price">
  <img src="https://img.shields.io/badge/ads-None-brightgreen" alt="Ads">
  <img src="https://img.shields.io/badge/internet-Not%20Required-blue" alt="Internet">
  <img src="https://img.shields.io/badge/status-QA%20Preview-yellow" alt="Status">
</p>

Overview

ECAE Photo Editor Pro is an advanced offline computational imaging and photo editing application developed for Android by ECAE Game Studios.

Designed to go beyond conventional mobile photo editing, the application combines mathematical image processing, layered composition, geometric transformations, scientific imaging, raster deformation, and precision pixel manipulation within a unified editing environment.

ECAE Photo Editor Pro is 100% free, contains no advertisements, and requires no internet connection for its editing functionality.

Key Features

Interactive Canvas Transform

- Multitouch canvas navigation.
- Simultaneous translation, rotation, and scaling.
- Gesture Fusion technology.
- Intelligent touch-pointer tracking.
- Adjustable transformation pivots.
- Numeric transformation controls.
- Independent viewport and layer manipulation.
- Horizontal and vertical flipping.
- Nonuniform scaling and geometric skew.

Advanced Layer Editing

- Nondestructive affine layer placement.
- Linked layer masks.
- Layer-based image composition.
- Floating selections.
- Undo and Redo functionality.
- Editable project preservation.
- Native-resolution raster operations.

ECAE Liquify Pencil

An advanced raster deformation engine powered by mathematical inverse displacement fields.

- 13 deformation modes.
- Bounded displacement processing.
- Protected image regions.
- Interactive deformation previews.
- Native-resolution application.
- Alpha-aware image processing.

Mesh Warp

- Triangulated geometric deformation grids.
- Interactive mesh manipulation.
- Validated inverse coordinate mapping.
- Controlled local image distortion.
- Selection-constrained deformation.

Perspective Transform

- Inverse homography transformations.
- Perspective correction.
- Geometric image manipulation.
- Interactive transformation previews.
- Native-resolution raster application.

Advanced Region Selection

- Rectangular and square selections.
- Polygon selections.
- Boolean selection operations.
- Feathered selection boundaries.
- Floating cut and copy.
- Boundary-only placement.
- Mathematical coverage calculations.

Computational Imaging Tools

The application retains an extensive collection of previously implemented imaging technologies, including:

- Professional image filters and looks.
- Mathematical expression processing.
- Math Lab.
- Pixel Microscope.
- Spectral imaging tools.
- Wavelet processing.
- Gaussian image processing.
- Editable filter stacks.
- Batch Studio.
- Large Photo Studio.
- Advanced image resampling.
- Scientific image analysis.
- LUT processing.
- OpenRaster support.

Inherited tools remain included, although their complete runtime validation is pending for this specific release.

Mathematical Processing

ECAE Photo Editor Pro incorporates mathematical techniques including:

- Affine transformation matrices.
- Inverse homography.
- Inverse displacement fields.
- Triangulated mesh interpolation.
- Gaussian convolution.
- Boolean region mathematics.
- Alpha compositing.
- Bilinear interpolation.
- Nearest-neighbor interpolation.
- Bicubic resampling.
- Mitchell resampling.
- Lanczos resampling.
- Area resampling.

Resampling availability varies by editing and export operation.

Privacy

ECAE Photo Editor Pro is designed around local image processing and user privacy.

- No advertisements.
- No bundled tracking components.
- No network permissions.
- No broad storage permissions.
- No bundled third-party AI models.
- Offline image processing.
- Android system file picker integration.

Images and editable projects are processed locally on the device.

Supported Languages

The application includes localization infrastructure for:

- English
- Spanish
- Simplified Chinese
- Hindi

Complete localization coverage remains under development.

System Requirements

Specification| Requirement
Platform| Android
Minimum Android version| Android 10
Minimum SDK| API 29
Target SDK| API 35
Application version| 0.6.0
Version code| 10
Internet connection| Not required for editing
Price| Free
Advertisements| None
License| Proprietary Freeware
Distribution status| QA Preview

Installation

1. Download ECAE Photo Editor Pro.apk from the GitHub Releases section.
2. Open the downloaded APK.
3. Allow installation from the selected source if Android requests permission.
4. Install the application.
5. Launch ECAE Photo Editor Pro.

Existing users should back up their editable projects before updating.

Do not uninstall an existing installation to bypass a signing certificate conflict without first securing your projects and application data.

Projects using the new v4 affine placement format are not backward compatible with version 0.5.0.

Source Code

The Android Studio source archive is provided for inspection and authorized development purposes.

The project uses:

- Java 17 source compatibility.
- Android SDK Platform 35.
- Android Build Tools 35.0.0.
- Gradle 8.11.1.
- Android Gradle Plugin 8.9.1.
- Native Android framework APIs.

No additional third-party runtime libraries are bundled.

Building the application

Extract the source archive and open the project directory in Android Studio.

Run:

./gradlew :app:assembleRelease

To compile the application, instrumentation tests, and Android Lint checks:

./gradlew :app:assembleRelease :app:assembleDebugAndroidTest :app:lintRelease

The standard release build requires an authorized signing configuration before distribution.

Private signing keys are not included.

Quality Assurance

Version 0.6.0 is distributed as a QA Preview.

Reported validation includes:

- Android 10 emulator installation and startup.
- Interactive canvas gesture testing.
- Affine transformation validation.
- Project migration testing.
- Region mathematics validation.
- Package identity and privacy testing.
- Gradle release compilation.
- Android Lint analysis.
- Millions of host-side mathematical validation checks.

Physical-device testing and comprehensive validation of inherited features remain outstanding.

Consult the accompanying QA report for exact results, limitations, and outstanding release gates.

Proprietary Freeware License

Copyright © 2026 Edmundo Alemany (EdWorldAE) — ECAE Game Studios. All rights reserved.

ECAE Photo Editor Pro is proprietary software distributed as freeware.

Permission is granted to download, install, and use the official application free of charge for personal and professional purposes.

The application, source code, original assets, branding, mathematical implementations, documentation, and associated intellectual property remain the property of their respective copyright holders.

Unless expressly authorized in writing by ECAE Game Studios, users may not:

- Sell, sublicense, or commercially redistribute the software.
- Redistribute modified versions of the application.
- Publish or redistribute the proprietary source code.
- Create or distribute unauthorized derivative applications.
- Rebrand the software or claim ownership of its original development.
- Remove copyright notices or proprietary rights declarations.
- Reverse engineer or decompile the software, except where expressly permitted by applicable law.

The availability of source code does not constitute an open-source license or a transfer of intellectual property rights.

Third-party components and development tools remain subject to their respective licenses.

THE SOFTWARE IS PROVIDED “AS IS,” WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT.

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE COPYRIGHT HOLDERS SHALL NOT BE LIABLE FOR DAMAGES, DATA LOSS, OR OTHER CLAIMS ARISING FROM THE USE OR INABILITY TO USE THE SOFTWARE.

All rights not expressly granted are reserved.

Developer

ECAE Game Studios

Created and developed by Edmundo Alemany (EdWorldAE).

100% Free. No ads.

Create. Refine. Transform. Beyond Pixels.
