<p align="center"><img src="Halo.png" width="128" alt="Halo logo"></p>
<h1 align="center">Halo</h1>
<p align="center"><strong>Drag. Convert. Drop.</strong><br>Native file conversion for Windows.</p>
<p align="center"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4" alt="Windows"> <img src="https://img.shields.io/badge/.NET-8-512BD4" alt=".NET 8"> <img src="https://img.shields.io/badge/Platform-x64-555" alt="x64"></p>
<p align="center"><a href="#features">Features</a> · <a href="#how-it-works">How it works</a> · <a href="#downloads">Downloads</a> · <a href="#build">Build</a></p>

Halo makes file conversion part of a normal Windows drag-and-drop operation. Hold Caps Lock to open a golden radial menu, select a format, and drop the converted file at its destination.

## Features

- **Native radial menu** integrated with Windows Explorer through Win32 hooks and OLE drag-and-drop.
- **Local conversion** for images, documents, media, PDFs and archives.
- **Batch processing** to convert groups of files or package them into archives.
- **PDF tools** to create image PDFs and export numbered pages or a tall PNG.
- **Lightweight tray workflow** with no main application window.

## How it works

1. Start Halo and drag a file in Explorer.
2. Hold Caps Lock to open the format ring.
3. Hover the desired output and release Caps Lock while continuing to hold the mouse button.
4. Drop the converted file at its destination.

If Windows cannot complete the drop, Halo saves the output beside the source with a unique name.

## Downloads

| Edition | Source | Date |
| --- | --- | --- |
| Radial converter | [Current source archive](Halo-radial-source.zip) | December 4, 2026 |
| Original image converter | [Historical source archive](Halo-source.zip) | December 2, 2026 |

## Supported formats

| Category | Examples |
| --- | --- |
| Images | PNG, JPEG, WebP, GIF, TIFF, HEIC, SVG, ICO, CUR |
| Media | MP4, MOV, MKV, WebM, MP3, WAV, FLAC, AAC |
| Documents | DOCX, PPTX, PDF, TXT, Markdown, HTML |
| Archives | ZIP, 7Z, TAR, TAR.GZ, RAR input |

Available output formats depend on the input. Media conversion uses FFmpeg, HEIC uses Windows codecs, and Office PDF conversion uses LibreOffice.

## Build

Extract the current source archive, install the .NET 8 x64 SDK, and run:

```powershell
dotnet build Halo.sln
dotnet run --project Halo/Halo.csproj
dotnet run --project Halo.Checks/Halo.Checks.csproj
```

The current source contains the detailed build instructions, dependency requirements and format matrix. Release builds require a valid Six Labors license.

## Engineering

Written in C# using .NET 8, WPF, Win32 and OLE. See [validation results](VALIDATION.md) for recorded conversion and Windows interaction checks.

## Release history

| Snapshot | Highlights |
| --- | --- |
| December 4, 2026 | Expanded format support, batch conversion, PDF exports and drag handoff |
| December 2, 2026 | Original tray-based image converter |
