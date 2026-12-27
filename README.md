<p align="center"><img src="assets/branding/banner.png" alt="Folio by Inertis Studios: your entire creative library. Free for Windows 10 and 11." width="100%"></p>

<h1 align="center">Inertis Folio</h1>

<p align="center"><b>Your entire creative library.</b><br>A free Windows app for artists and game developers with thousands of textures, models and sounds spread across folders and drives. Search them all in one place, preview them, and leave every file exactly where it is.</p>

<p align="center">
<a href="https://github.com/ABritishGameDev/inertis-folio-releases/releases/download/v0.7.0/InertisFolio-0.7.0-Setup.exe"><img src="assets/branding/button-download.png" alt="Download Folio 0.7.0 for Windows" height="46"></a>
</p>

<p align="center">
<b>Free</b> · Public preview · Windows 10 (1809 or later) or Windows 11, 64-bit · 19 MB download<br>
<a href="https://inertisstudios.co.uk/software/folio">Website</a> · <a href="docs/getting-started.md">Getting started</a> · <a href="docs/features.md">Documentation</a> · <a href="https://github.com/ABritishGameDev/inertis-folio-releases/releases">All releases</a> · <a href="https://ko-fi.com/inertisstudios">Support on Ko-fi</a>
</p>

<p align="center"><img src="assets/screenshots/01-main-library.png" alt="Folio showing a medieval workshop library: a grid of stone, wood and parchment textures, 3D models and sound waveforms, with a castle stone texture selected and enlarged in the inspector." width="100%"></p>

## What does it do?

Point Folio at the folders and drives where your creative files live. It builds one searchable catalogue with thumbnails, details, tags, ratings and licences.

**Folio does not move, rename, upload or change your files.** It keeps a list of where they are, and everything you add, such as tags and notes, lives in that list.

## Why would I use it?

- **You know you have it somewhere.** Search across every folder and drive at once, not one Explorer window at a time.
- **You want to see it, not open it.** Look at textures, spin models and check waveforms without starting an editor.
- **You keep buying or downloading the same thing twice.** Find identical files and lookalike images, and see how much space they use.
- **You are gathering assets for a scene.** Put them in a project without copying anything.
- **You need to know what you are allowed to use.** Record the licence and credit for each asset and export a report before you publish.

## See it in action

**Find a texture by typing part of a name or tag.**

<img src="assets/demonstrations/find-a-texture.gif" alt="Typing stone into Folio's search and opening the matching castle stone texture and its details" width="100%">

**Preview a model without opening a 3D program.**

<img src="assets/demonstrations/preview-a-model.gif" alt="An anvil model rotating in Folio's preview, then shown with its material colour and a bounding box" width="100%">

**See a material as one thing, not six files.**

<img src="assets/screenshots/05-material-maps.png" alt="The Materials workspace with five castle stone maps grouped together and a lit sample of the surface" width="100%">

**Review duplicates and similar images.**

<img src="assets/demonstrations/review-duplicates.gif" alt="Folio's Duplicates workspace listing identical files and similar images" width="100%">

<sub>Recorded from the 0.7.0 build on Windows. Waiting time between steps is shortened. [Watch the overview video](assets/demonstrations/overview.mp4).</sub>

## Find the asset you remember, even when you have forgotten its filename

You might remember that it was a stone wall, that it was tileable, or that you used it in the castle scene. Any of those can find it.

- **Search** covers file names, folder paths, tags and notes together.
- **Browse** by type: 3D models, images and textures, audio, video, fonts, documents and more.
- **Filter** by name, folder, drive, extension, tag, main colour, date, file size, image size, triangle count, rating, licence, project and duplicates.
- **Save a search**, or turn it into a smart collection that keeps itself up to date.
- **Look for lookalikes** with similar image search, which finds resized or edited copies.

<img src="assets/screenshots/03-filters.png" alt="Folio's filters, from folder and drive to main colour, licence, project and duplicates" width="100%">

### How it treats your files

| Question | Answer |
| --- | --- |
| **Are my files moved or copied?** | No. Folio stores the location and works from the original |
| **How do I add an external drive?** | Choose **+ Add library** and pick the drive or a folder on it |
| **What happens when I unplug a drive?** | Its assets stay in the catalogue, marked unavailable after the next scan. Tags, notes and licences are kept. Plug it in and scan again |
| **What if I move or rename a file outside Folio?** | Folio sees the old one as missing and the new one as new. It does not relink them yet |
| **How are duplicates found?** | Files of the same size are compared by SHA-256, so only byte-for-byte copies are grouped. Similar images are a separate, looser check |
| **Does it delete duplicates?** | Never. It shows where they are and you decide |
| **How do project collections work?** | They are lists of references. One asset can be in many projects and takes no extra space |
| **Where is licence information kept?** | In your local catalogue, along with creator, source, credit line and permissions |
| **Does it need the internet?** | No. It only goes online when you check for updates |

## Features

| | |
| --- | --- |
| <img src="assets/screenshots/15-guided-setup.png" alt="Folio's setup guide offering to set up a library or try the demo library"> **Guided setup.** Pick folders, see how much there is, and browse while it scans. | <img src="assets/screenshots/14-3d-inspection.png" alt="An anvil model with its bounding box, material colour and size"> **3D inspection.** Turn, zoom and measure OBJ, STL, PLY, glTF and GLB models. |
| <img src="assets/screenshots/07-audio-preview.png" alt="Four forge sounds with waveforms"> **Audio.** Waveforms and playback for WAV files. | <img src="assets/screenshots/10-project-collection.png" alt="A Blacksmith scene project with a status and licence for each asset"> **Projects.** Gather assets by reference, with notes, a status and a missing file check. |
| <img src="assets/screenshots/08-exact-duplicates.png" alt="Duplicate groups with file locations and recoverable space"> **Duplicates.** Identical files, where they are and what they cost you. | <img src="assets/screenshots/11-licence-manager.png" alt="A licence record with creator, permissions and credit text"> **Licences.** Permissions, credit lines and warnings for anything without a record. |

[See every feature](docs/features.md)

## Getting started

1. Install Folio and open it.
2. Choose **Set up my library** and pick a folder with some textures, models or sounds in it. Start with one folder, not a whole drive.
3. Check the estimate and start. You can browse while it scans.
4. Type a word in the search box, or press **Ctrl+K** to jump there.
5. Select an asset, open **Metadata**, add a tag and a rating, then **Save metadata**.

No assets to hand? Choose **Try the demo library** instead. The longer version is in [Getting started](docs/getting-started.md).

## System requirements

| | |
| --- | --- |
| **Operating system** | Windows 10 (version 1809 or later) or Windows 11, 64-bit |
| **Download** | 19 MB |
| **Installed size** | (measured on release) |
| **Your library** | Stays where it is. Folio adds a catalogue and small preview images |
| **Other downloads** | None. FFmpeg is optional, for video frames and compressed audio details |
| **Graphics card** | Not needed. Previews are drawn by the processor |
| **Internet** | Not needed after download |

No minimum processor or memory has been measured yet. [More detail](docs/system-requirements.md)

## Installation

1. [Download `InertisFolio-0.7.0-Setup.exe`](https://github.com/ABritishGameDev/inertis-folio-releases/releases/download/v0.7.0/InertisFolio-0.7.0-Setup.exe) from this repository.
2. Run it. It installs for your user account and does not need administrator rights in normal use.
3. The installer is **not code-signed yet**, so SmartScreen may warn about an unknown publisher. If you downloaded it from this page, choose **More info**, then **Run anyway**. Keep your antivirus on.

SHA-256: `982ae6195d8ff4f3fa204c1df10f35b509189d2dbf0e546061fb16570fc19b2f`

[Checking the file, updating and uninstalling](INSTALLATION.md)

## Compatibility

| Support | Formats |
| --- | --- |
| **Full preview** | PNG, JPEG, BMP, WebP, TIFF, TGA · WAV (PCM) · plain text, Markdown, common source code, JSON and XML |
| **Partial preview** | DDS, PSD (flattened image) · OBJ, STL, PLY, glTF, GLB (shape and flat material colours, no textures) |
| **Needs FFmpeg installed** | MP4, MOV, AVI, MKV, WebM (still frames and a short silent clip) · MP3, FLAC, OGG, M4A (details only) |
| **Listed, no preview** | FBX, USD, Blender, EXR, HDR, SVG, Unreal, Unity and Roblox files, PDF, Word, fonts, archives |

Listed files can still be searched, tagged, rated, grouped and licensed. [Full format table](docs/compatibility.md)

## Included examples

A small demo library is built in. A larger medieval workshop library, also made by us, is in [`examples/`](examples): textures with their maps, models, sounds and some deliberate duplicates. [How to use it](docs/examples.md)

## Frequently asked questions

**Is it really free?** Yes. No account, trial, limits or locked features.

**Can it damage my files?** Folio opens originals for reading only. It has no command to delete, move or rename them. Copying a project to a folder makes new copies, and never replaces a file.

**Does it use AI?** No.

**Can it work on a network drive?** You can add a mapped drive, but it has not been tested enough for us to promise it.

[More questions](FAQ.md)

## Known limitations

- FBX, USD and Blender files are listed but not previewed.
- Materials are grouped from file names, so unusual names may need correcting by hand.
- Moved or renamed files are not relinked automatically.
- Deleting a catalogue without a backup loses your tags and notes, so keep automatic backups on.

[Full list](docs/known-limitations.md)

## Reporting bugs

[Report a bug](https://github.com/ABritishGameDev/inertis-folio-releases/issues/new?template=bug-report.yml). The form asks for your version, Windows version and steps. Please leave out passwords, personal details and confidential project files. Security problems go through [SECURITY.md](SECURITY.md), not a public issue.

## Requesting features

[Suggest a feature](https://github.com/ABritishGameDev/inertis-folio-releases/issues/new?template=feature-request.yml). The most useful requests describe the problem you are trying to solve and what you do today instead.

## Roadmap

Next up are finding files that have been moved, testing on more PCs, and a code-signed installer. The full list, with released and planned work kept apart, is in [ROADMAP.md](ROADMAP.md).

## Support development

Folio is free, with no accounts, adverts, subscriptions or locked features. If it saves you time you can [support Inertis Studios on Ko-fi](https://ko-fi.com/inertisstudios). Donations are optional and unlock nothing.

## Inertis Studios

[Website](https://inertisstudios.co.uk/) · [YouTube](https://www.youtube.com/@InertisStudios) · Other free apps: [NodeTrace](https://github.com/ABritishGameDev/inertis-nodetrace-releases) (test gameplay logic), [Voice Studio](https://github.com/ABritishGameDev/inertis-voice-studio-releases) (generate speech locally)

<sub>Inertis Folio is proprietary freeware, © 2026 Inertis Studios Ltd. This repository holds installers and documentation, not source code. See [LICENSE.md](LICENSE.md) and [PRIVACY.md](PRIVACY.md).</sub>
