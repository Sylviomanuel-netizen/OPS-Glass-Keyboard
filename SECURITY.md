# Security and privacy

OPS GLASS is an experimental input method. A keyboard can observe what is typed, so review source and permissions before use and keep a working recovery keyboard enabled. It has not received a full security, privacy, dependency or accessibility audit.

The operator-reported `0.1.1-alpha` merged manifest declared `READ_USER_DICTIONARY`, `WRITE_USER_DICTIONARY`, `RECEIVE_BOOT_COMPLETED`, and `VIBRATE`, plus an app-specific non-exported receiver permission. It did not declare internet, microphone or contacts permissions. The source still includes upstream clipboard and gesture-data providers; behavior, retention and sharing paths require further review.

For non-sensitive problems, use the repository's issue tracker. Do not post typed text, credentials, private images, signing keys or unredacted logs. Check GitHub's Security tab for available confidential reporting options.
