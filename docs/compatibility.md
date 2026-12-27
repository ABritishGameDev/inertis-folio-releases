# Format compatibility

For version 0.6.4. We opened a sample of every format in the first four groups with this version. Real files vary, so an unusual variant may still not preview.

**What the words mean**

- **Full preview**: thumbnail, larger interactive preview and technical details.
- **Partial**: a useful preview with something left out, as noted.
- **Details only**: technical details without a picture.
- **Needs FFmpeg**: works after you install FFmpeg yourself.
- **Listed**: found, searched, tagged, rated, grouped and licensed, without a preview.
- **Unsupported**: not picked up by a scan.

| Type | Format | Support | Notes |
| --- | --- | --- | --- |
| **Images** | PNG, JPEG, BMP, WebP, TIFF, TGA | Full preview | Up to about 32 megapixels. Shown scaled, with separate channels. First frame or page only |
| | DDS | Partial | Common variants |
| | PSD | Partial | The flattened image, not layers |
| | SVG, EXR, HDR | Listed | |
| **3D models** | OBJ, STL | Partial | Shape and wireframe, no textures. Up to 24 MB and 150,000 triangles |
| | PLY | Partial | ASCII files only |
| | glTF, GLB | Details only | Counts of meshes, materials and animations |
| | FBX, USD, Blender | Listed | |
| **Audio** | WAV | Full preview | PCM files. Waveform, details and playback up to 32 MB |
| | MP3, FLAC, OGG, M4A | Needs FFmpeg | Details only, no playback |
| | AAC | Needs FFmpeg | Not tested individually |
| **Video** | MP4, MOV, AVI, MKV, WebM | Needs FFmpeg | Still frames and a ten second silent clip |
| | MXF | Needs FFmpeg | Not tested individually |
| **Text and code** | TXT, Markdown, JSON, XML, common source and shader files | Full preview | Read-only, first 32 KB |
| **Game engines** | Unreal `.uasset`, `.umap` · Unity `.unity`, `.unitypackage` · Roblox `.rbxl`, `.rbxm` | Listed | `.uproject` shows as text |
| **Documents** | PDF, Word, RTF | Listed | |
| **Other** | Fonts, ZIP, RAR, 7z, TAR, GZ | Listed | Archives are not opened |
| **Everything else** | | Unsupported | [Ask for a format](https://github.com/ABritishGameDev/inertis-folio-releases/issues/new?template=feature-request.yml) |

## Windows

Windows 10 version 1809 or later and Windows 11, 64-bit. Checked on Windows build machines. A wide range of real PCs has not been tested yet.
