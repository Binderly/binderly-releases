<div align="center">

# Binderly

**Your card collection, beautifully organized.**

A free desktop app to catalog, organize and value your **Magic: The Gathering**, **Pokémon**, **Yu-Gi-Oh!** and **Disney Lorcana** cards.

[**Get it on the Microsoft Store**](https://apps.microsoft.com/detail/9P7PPFDJPF7T) ·
[**Download installers**](../../releases/latest) ·
[Website](https://binderlyapp.com) ·
[Privacy policy](privacy.md)

**English** · [Italiano](README.it.md)

</div>

---

> **This repository is the download hub.** It contains the official Binderly installers and the files the app uses to update itself. The source code is proprietary and not public.

## Download

| Platform | How to get it |
| --- | --- |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9P7PPFDJPF7T) (updates are delivered by the Store), or the installer from [Releases](../../releases/latest) |
| **macOS** | `.dmg` from [Releases](../../releases/latest), for Apple Silicon and for Intel |
| **Linux** | `.AppImage` or `.deb` from [Releases](../../releases/latest) |

Every release page lists the installers for all platforms. Pick the file that matches your system and run it.

## Updates

- **Microsoft Store version:** the Store updates it for you.
- **Version downloaded from here:** the app checks for new versions on its own (at most once a day) and offers the update. No background service, no telemetry.

## Verify your download

Every installer is built by the public [`build.yml`](.github/workflows/build.yml) workflow in this repository and carries a signed build provenance attestation. With the [GitHub CLI](https://cli.github.com/) you can check that a file really comes from that workflow:

```bash
gh attestation verify <downloaded-file> --repo Binderly/binderly-releases
```

## Privacy

Without an account, Binderly collects no personal data: your collection stays on your computer. Read the full [privacy policy](privacy.md) (also at [binderlyapp.com/privacy](https://binderlyapp.com/privacy)).

## For maintainers

`.github/workflows/build.yml` is a copy of `ci/public-build.yml` from the private code repository. **Do not edit it here**: the release process stops if the two copies differ.

## License and disclaimer

The source code is proprietary. All rights reserved.

Binderly is an unofficial, fan-made project. It is not affiliated with, endorsed or sponsored by any card game publisher, including Wizards of the Coast, Konami, The Pokémon Company and Ravensburger. Card names, images and symbols belong to their respective owners.
