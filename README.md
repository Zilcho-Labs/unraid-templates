# Zilcho Labs — Unraid Templates

Official Unraid Community Applications template repository for [Zilcho Labs](https://zilcholabs.com) self-hosted apps.

## Included Apps

| App | Template | Description | Project & Support |
|---|---|---|---|
| **Zilcho Forge Media** | [`templates/zilcho-forge.xml`](templates/zilcho-forge.xml) | Shrink your movie and TV library to H.265, H.264, or AV1 with glowing status folders, Intel QuickSync / VAAPI / NVIDIA NVENC or CPU encoding, VMAF quality scoring, and a safe Waiting to Delete review folder. | [Zilcho-Labs/zilcho-forge](https://github.com/Zilcho-Labs/zilcho-forge) |
| **Zilcho Subs** | [`templates/zilcho-subs.xml`](templates/zilcho-subs.xml) | Local AI subtitle and song lyric generator for your media library using Whisper speech recognition (Vulkan GPU + CPU) and offline translation. | [Zilcho-Labs/zilcho-subs](https://github.com/Zilcho-Labs/zilcho-subs) |

## Repository Structure

- `ca_profile.xml` — Repository profile read by Unraid Community Applications.
- `LICENSE` — MIT License for these template files (individual apps carry their own licenses, such as GPL-3.0-or-later).
- `icons/` — Zilcho Labs repository icon.
- `templates/` — One Docker `<Container version="2">` XML template per app.

## Adding Future Apps

To add a new Zilcho Labs app later without re-registering this repository in Community Applications:

1. Add a new `<Container version="2">` template file under `templates/<app-name>.xml` with `<TemplateURL>` set to `https://raw.githubusercontent.com/Zilcho-Labs/unraid-templates/main/templates/<app-name>.xml`.
2. Add the app to `ca_profile.xml` and the table above, then push to `main`.
3. Community Applications picks up the new template automatically on its next catalog sync.

## Installing on Unraid

Open the **Apps** tab (Community Applications) on your Unraid server and search for **Zilcho Labs**, **Zilcho Forge**, or **Zilcho Subs**.

For help, bug reports, or feature requests, open an issue in the matching app repository above.
