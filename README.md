# Melody Sketch

Sketch a melody with one sine voice, custom pitches, grace notes, editable bends and rhythm controls. Export it as WAV or MIDI.

## Mac beta 0.8.1-beta.1

[Download the Mac installer](https://github.com/aakash-rajan/melody-sketch-releases/releases/download/v0.8.1-beta.1/Melody-Sketch-0.8.1-beta.1-macOS-universal-release.pkg) · [Release notes](https://github.com/aakash-rajan/melody-sketch-releases/releases/tag/v0.8.1-beta.1) · [Browser instrument](https://melodysketch.in/)

The universal installer includes AU, VST3 and standalone for Apple Silicon and Intel. This update fixes a Mac upgrade error and moves the plug-in listing to **Seventh May Softworks**. The AU and VST3 identifiers and melody engine are unchanged from 0.8.0.

The installer is signed by Aakash Rajan and notarized by Apple with a stapled ticket. It passed Gatekeeper, clean installation, an upgrade from the 0.6 standalone app alone, reinstallation, AU and VST3 validation, standalone launch and removal on Apple Silicon and Intel Macs running macOS 15.

**Hands-on Logic Pro and Ableton Live verification is pending for this beta.** macOS 11 is the build target. Older versions remain unverified. Try a new session or a copy of an existing project. Use the [first-run check](https://github.com/aakash-rajan/melody-sketch-releases/releases/download/v0.8.1-beta.1/DAW-First-Run-Check.txt) to test playback, session recall and export.

## Get started

1. Quit your DAW and the standalone app. Open the downloaded .pkg and follow the installer.
2. Look for **Seventh May Softworks** in the plug-in browser. In Logic Pro, choose the AU on a software instrument track. In Live, choose the VST3 on a MIDI track. Enable the VST3 system folder and rescan if needed.
3. Leave DAW sync on and start the host transport. Press Play in Melody Sketch if you need to arm it. No MIDI clip is required. In standalone, choose an audio output and press Play.

Use Shape, Notes, Rhythm and Ideas to set up phrases and save takes. Musical changes in the native instrument take effect at the next phrase boundary during playback. The browser instrument auditions changes immediately.

## Support

[Report a bug or ask a question](https://github.com/aakash-rajan/melody-sketch-releases/issues/new/choose). Include your version, system, browser or DAW, and steps to reproduce the problem. Issues are public. Leave out private projects and credentials.

Set MIDI receivers to a pitch bend range of ±24 semitones. WAV preserves the sine melody with bends and edits, excluding the click, root drone, backing tracks and DAW effects. Choose scale notes manually.

Installer SHA-256 `6d2cbb7c7986510caf5f6553e52725f1d716b7c24f49a934b43094b8ddac6a2d`

GitHub’s automatic source archives contain public release and support files. Use the Mac installer above for the plug-in.
