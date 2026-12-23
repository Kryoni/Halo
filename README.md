<p align="center"><img src="Halo.png" width="128" alt="Halo logo"></p>
<h1 align="center">Halo</h1>
<p align="center"><strong>Drag. Convert. Drop.</strong><br>Native file conversion for Windows.</p>
<p align="center"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4" alt="Windows"> <img src="https://img.shields.io/badge/.NET-8-512BD4" alt=".NET 8"> <a href="https://github.com/eeliasi/Halo/releases/tag/v1.10.0"><img src="https://img.shields.io/badge/Release-1.10.0-FFCD59" alt="Release 1.10.0"></a></p>
<p align="center"><a href="#demo">Demo</a> · <a href="#downloads">Download</a> · <a href="#features">Features</a> · <a href="#how-it-works">How it works</a> · <a href="#release-history">Release history</a></p>

Halo makes file conversion part of a normal Windows drag-and-drop operation. Hold Caps Lock to open a golden radial menu, select a format, and drop the converted file at its destination.

## Demo

See Halo convert files and export PDF pages in the 26-second promotional demo.

https://github.com/user-attachments/assets/e83a86f7-2a46-4899-8956-3a67363ed3b5

[Download the promotional video (MP4)](https://github.com/eeliasi/Halo/raw/refs/heads/main/Halo-LinkedIn-PDF.mp4)

## Downloads

| Version | Windows x64 | Source |
| --- | --- | --- |
| **1.10.0** (latest) | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.10.0/Halo.exe) | [Current source](https://github.com/eeliasi/Halo/releases/download/v1.10.0/Halo-radial-source.zip) |
| 1.0.0 | [Halo.exe](https://github.com/eeliasi/Halo/releases/download/v1.0.0/Halo.exe) | [Original source](https://github.com/eeliasi/Halo/releases/download/v1.0.0/Halo-source.zip) |

[View all 25 releases](https://github.com/eeliasi/Halo/releases).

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

The source archive contains detailed build instructions and dependency requirements. Release builds require a valid Six Labors license.

## Engineering

Written in C# using .NET 8, WPF, Win32 and OLE. See [validation results](VALIDATION.md) for recorded conversion and Windows interaction checks.

## Release history

Semantic version numbers were assigned retrospectively to recovered Windows x64 development builds. Each release includes its archived executable. Original and current source archives are available with the corresponding releases; intermediate historical source revisions were not preserved.

| Version | Changes |
| --- | --- |
| [1.10.0](https://github.com/eeliasi/Halo/releases/tag/v1.10.0) | Numbered PDF page export |
| [1.9.0](https://github.com/eeliasi/Halo/releases/tag/v1.9.0) | Tall PDF PNG export |
| [1.8.0](https://github.com/eeliasi/Halo/releases/tag/v1.8.0) | Batch image conversion |
| [1.7.0](https://github.com/eeliasi/Halo/releases/tag/v1.7.0) | Code and data exports |
| [1.6.0](https://github.com/eeliasi/Halo/releases/tag/v1.6.0) | Text and source conversion |
| [1.5.4](https://github.com/eeliasi/Halo/releases/tag/v1.5.4) | Golden radial petals |
| [1.5.3](https://github.com/eeliasi/Halo/releases/tag/v1.5.3) | Animated drag pointer |
| [1.5.2](https://github.com/eeliasi/Halo/releases/tag/v1.5.2) | New Halo Folder |
| [1.5.1](https://github.com/eeliasi/Halo/releases/tag/v1.5.1) | Posy drag pointer |
| [1.5.0](https://github.com/eeliasi/Halo/releases/tag/v1.5.0) | Batch file operations |
| [1.4.2](https://github.com/eeliasi/Halo/releases/tag/v1.4.2) | PDF text detection |
| [1.4.1](https://github.com/eeliasi/Halo/releases/tag/v1.4.1) | Gold glow design |
| [1.4.0](https://github.com/eeliasi/Halo/releases/tag/v1.4.0) | Annular petals |
| [1.3.8](https://github.com/eeliasi/Halo/releases/tag/v1.3.8) | Deferred file delivery |
| [1.3.7](https://github.com/eeliasi/Halo/releases/tag/v1.3.7) | Single-drag repair |
| [1.3.6](https://github.com/eeliasi/Halo/releases/tag/v1.3.6) | Fast conversion on release |
| [1.3.5](https://github.com/eeliasi/Halo/releases/tag/v1.3.5) | Conversion speed |
| [1.3.4](https://github.com/eeliasi/Halo/releases/tag/v1.3.4) | Continuous drag |
| [1.3.3](https://github.com/eeliasi/Halo/releases/tag/v1.3.3) | Drag priority fix |
| [1.3.2](https://github.com/eeliasi/Halo/releases/tag/v1.3.2) | Dictation coexistence |
| [1.3.1](https://github.com/eeliasi/Halo/releases/tag/v1.3.1) | File-only Caps Lock activation |
| [1.3.0](https://github.com/eeliasi/Halo/releases/tag/v1.3.0) | Universal format conversion |
| [1.2.0](https://github.com/eeliasi/Halo/releases/tag/v1.2.0) | HEIC and HEIF support |
| [1.1.0](https://github.com/eeliasi/Halo/releases/tag/v1.1.0) | Radial format selection |
| [1.0.0](https://github.com/eeliasi/Halo/releases/tag/v1.0.0) | Original image converter |


## Radial menu preview

<p align="center"><img src="Halo-preview.png" width="340" alt="Halo golden radial conversion menu"></p>

## License and credits

Halo is a personal, noncommercial portfolio project. Copyright © 2026 Ethan Eliasi. Third-party components have their own licenses. Cursor artwork credits, package information and available original license texts are provided in [Third-party notices](THIRD-PARTY-NOTICES.md) and [dependency license files](dependency-licenses.zip). Historical releases are development builds.
