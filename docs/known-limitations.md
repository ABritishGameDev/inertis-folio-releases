# Known limitations

For version 0.7.0, a public preview.

## Finding and organising

- Files that are moved or renamed outside Folio are not relinked. The old entry becomes unavailable and the new file starts without your tags.
- Materials are grouped by file name within a folder. Unusual names may need correcting by hand.
- Image size and triangle filters only match files that Folio has analysed.
- Scanning is started by you, or by an optional timed rescan. Folio does not watch folders live.

## Previews

- FBX, USD, Blender, EXR, HDR and SVG have no preview.
- Models show shape and flat material colours: no image textures, rigs or animation.
- Only WAV files play. Video has no sound.
- The preview is a scaled copy without colour management. Do not use it to judge exact colour.
- Previews run in a separate, limited process, which is not a full security sandbox.

## Backups

- Catalogue backups hold tags, notes, collections and licences. They do **not** contain your asset files.

## Testing so far

- Automated tests, plus install, reinstall and uninstall checks, run on Windows build machines for every version.
- Not yet tested on a wide range of real PCs, with screen readers, on network drives, or with very large real libraries.

## Installer

- Not code-signed yet, so Windows shows an unknown publisher warning.
