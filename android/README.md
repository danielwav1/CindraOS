# CindraOS Mobile — Android guest edition

**Status: foundation / not bootable yet**  
**Track:** experimental Android 17 guest for OneOS  
**Primary device target:** Samsung Galaxy A36 5G (SM-A366 family; Snapdragon 6 Gen 3)  
**Visual direction:** original iOS-inspired interface, using CindraOS branding

This is a separate product track. It does not replace or alter the Debian 13 / XFCE CindraOS desktop distribution.

## Product goal

CindraOS Mobile should feel calm, modern and exceptionally responsive while keeping its background footprint small. It is designed first as an Android guest system managed by OneOS, not as a conventional flashable Samsung firmware package.

The intended experience:

- A clean home screen with an original icon family, restrained widgets and a simple dock.
- A cohesive lock screen, notification shade and quick settings design.
- Soft, short, interruptible motion; no animation should delay an input.
- Translucent surfaces used selectively. Avoid expensive full-screen blur and continuous background effects.
- Dark graphite surfaces with Cindra red as a restrained accent; optional light appearance.
- Minimal preinstalled apps and services. No analytics, telemetry or background reporting.
- Android accessibility, security, permission and privacy controls remain intact.

The interface may take inspiration from the clarity and spacing of iOS, but must use original artwork, icons, sounds and layouts rather than copying Apple's assets or proprietary UI implementation.

## Target and execution model

The first target is the Galaxy A36 5G, model family SM-A366, with Snapdragon 6 Gen 3.

The current OneOS project documentation lists the Galaxy A36 as an accepted device and documents Android 17 / One UI 9 as the normal environment for its Android guest workflow. That does **not** mean every guest image is stable on the A36: compatibility reports differ by image and by test session. CindraOS must have its own explicit device-and-image validation before it is advertised as working.

OneOS runs a second Android userspace alongside the Samsung host. It is not a normal bootloader-flashed ROM. The guest relies on the host's running kernel and compatible host/vendor interfaces. Therefore:

- Do not package a replacement kernel or claim this is a standalone A36 firmware.
- Build a guest userspace image and the exact, separately validated compatibility payloads required by the supported OneOS importer.
- Keep host One UI and guest data boundaries intact.
- Never weaken OneOS safety checks to make an image appear compatible.
- Keep the existing CindraOS Linux build and release pipeline completely independent.

## Proposed software base

Use a reproducible Android 17 userspace build based on a suitable, license-compliant AOSP-derived source tree. Select the base only after verifying that its framework, system apps and build outputs can be adapted to the OneOS guest model.

The first prototype should prioritize:

1. A bootable, minimal Android userspace.
2. Working setup wizard, launcher, Settings, System UI and navigation.
3. Display, touch, audio, Wi-Fi, Bluetooth, camera, telephony and sensors validated individually on the A36 guest.
4. A CindraOS visual layer implemented with maintainable overlays and original apps/assets.
5. A measured performance profile, not speculative "RAM optimizer" tweaks.

Do not remove Android security components, permission enforcement, verified package checks or core process isolation for the sake of benchmark numbers.

## Performance principles

- Keep the base package set small; remove only optional user-facing apps after dependency checks.
- Prefer platform-native components over always-running customization services.
- Keep background services opt-in and justify every persistent process.
- Avoid fake RAM cleaners, task killers, aggressive process killing and undocumented kernel tweaks.
- Keep animations short, interruptible and refresh-rate aware.
- Use blur sparingly; provide an opaque fallback for reduced transparency and lower-end rendering paths.
- Measure cold boot, idle memory, app launch, frame pacing, battery drain and thermal behavior on real hardware before publishing claims.

## Repository layout planned for this track

The Android work should live under `android/` and must not be mixed into the Debian live-build directories.

- `android/product/` — product identity, feature flags and release metadata.
- `android/branding/` — original wallpapers, icons, sounds and visual tokens.
- `android/overlays/` — framework and System UI resource overlays.
- `android/build/` — reproducible image assembly and validation tooling.
- `android/device/` — A36-specific compatibility notes and test results.
- `android/docs/` — build, architecture, privacy and recovery documentation.

Only add a directory when it contains real, reviewable source. Do not commit generated system images, proprietary vendor blobs, private signing keys, device identifiers or personal diagnostic reports.

## Milestones

### M0 — foundation
- [x] Separate Android track documented.
- [x] Initial device and guest execution model recorded.
- [ ] Verify the exact OneOS importer version and its supported custom-image contract.
- [ ] Record the exact A36 model, build fingerprint and host version from a redacted device report.

### M1 — reproducible base
- [ ] Choose and pin an Android 17 source base.
- [ ] Produce a reproducible guest system image.
- [ ] Generate a software bill of materials and license inventory.
- [ ] Validate image structure and checksums without touching a phone.

### M2 — Cindra interface
- [ ] Original launcher, icon set, wallpaper and design tokens.
- [ ] Lock screen and System UI resource overlays.
- [ ] Quick settings, notifications and widgets.
- [ ] Light and dark themes; reduced-motion and accessibility support.

### M3 — device validation
- [ ] Validate the guest on the exact A36 variant using the supported OneOS workflow.
- [ ] Test calls, SMS, mobile data, Wi-Fi, Bluetooth, camera, audio, sensors and charging behavior.
- [ ] Test return to the Samsung host and confirm host data remains isolated.
- [ ] Run idle, thermal, battery and frame-pacing tests over repeatable sessions.

### M4 — experimental release
- [ ] Publish only after all required checks pass.
- [ ] Publish compatibility status per device, image revision and test date.
- [ ] Provide checksums, source revisions, known issues and a clear recovery warning.
- [ ] Keep experimental builds clearly separate from stable CindraOS Linux releases.

## Release gate

A successful image build alone is not a working ROM. Do not label a build "stable", "daily driver", "fast" or "fully compatible" until the A36 guest has passed the device, safety, functionality and performance checks above.

No flashable package, ready-to-install image or phone modification procedure is provided by this foundation commit. The current repository contains the Linux distribution; the Android source base and OneOS-compatible image pipeline still need to be implemented and validated.
