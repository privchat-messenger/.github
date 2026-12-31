# PrivChat Messenger

An end-to-end encrypted messenger with no servers. Every device is its own Tor onion service, and messages travel directly from one device to another. No phone number, no email, no account.

- Post-quantum key agreement (PQXDH: X25519 + ML-KEM-768) and Double Ratchet.
- Works without internet over Bluetooth, local Wi-Fi and LoRa mesh (Meshtastic, MeshCore).
- Android, iPhone, Windows, macOS, Linux and a bootable Live USB.
- Free and open source, GPL-3.0-or-later.

Website and downloads: https://privchat.wiki

## Repositories

| Repository | What it is |
| --- | --- |
| [privchat-core](https://github.com/privchat-messenger/privchat-core) | The shared core. Start here. |
| [privchat-android](https://github.com/privchat-messenger/privchat-android) | The Android app. |
| [privchat-desktop](https://github.com/privchat-messenger/privchat-desktop) | The desktop app for Windows, Linux and macOS. |
| [privchat-ios](https://github.com/privchat-messenger/privchat-ios) | The iPhone app shell. |
| [privchat-native](https://github.com/privchat-messenger/privchat-native) | The native libraries, in Rust. |
| [privchat-bot](https://github.com/privchat-messenger/privchat-bot) | The bot daemon. |
| [privchat-live](https://github.com/privchat-messenger/privchat-live) | What PrivChat Live, the bootable USB system, adds on top of Debian. |

The same code is on [Codeberg](https://codeberg.org/privchat-messenger) and [GitLab](https://gitlab.com/privchat-messenger).
