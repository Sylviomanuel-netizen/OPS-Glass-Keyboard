# Source provenance and validation

The source archive was reconstructed from HeliBoard commit `0c60dffb03a4e2e7a37cb82210f5299f93c03979`. All 2,198 files in the downloaded upstream archive were checked against GitHub tree blob identities before the recorded KB-03 and KB-04 transformations were applied. The launcher icon and manifest references were changed subsequently for the public source archive.

The operator reported that the prior HeliBoard-based `0.1.1-alpha` debug build completed successfully. Its reported APK SHA-256 was `eeb33b75962c9cec32817e394b2af2d3223af8212c777da7fc53f19696f8b9b2`. This is supplied build output, not an independently examined APK or device test. The repository's new icon changes mean its source has not been shown to produce that APK.

The source archive SHA-256 is `d8865854cb295cff84ded574d0559bd908f9e6d654ab3160667d64862b32a19f`. The operator-reported merged permissions were dictionary read/write, boot completed and vibration, plus an app-specific receiver permission; internet, microphone and contacts were absent. Privacy, provider behavior, spacebar, transparency, accessibility and physical-device compatibility require further validation.

The separately archived Hacker's Keyboard experiment was reconstructed from commit `0e1a65fe37b70dcb0f6b4e0e49cd8a9a23011d46`; all 577 upstream files were verified against their Git tree before the recorded compatibility changes, with the upstream voice JAR excluded. The `0.2.0-hk-alpha` archive has SHA-256 `d486023d32433bdbfcec3c6ba4a0b0af81be235b0bff55e0cbc6c720db355b82`. The operator reported its debug build completed and later reported an obscured spacebar. This does not establish full device or privacy validation.
