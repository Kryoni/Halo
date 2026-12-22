<p align="center"><img src="Halo/Assets/Halo.png" width="112" alt="Halo logo"></p>
<h1 align="center">Halo</h1>
<p align="center"><strong>Drag. Convert. Drop.</strong><br>A native Windows file converter built around a radial menu.</p>
<p align="center"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows" alt="Windows 10 and 11"> <img src="https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet" alt=".NET 8"> <img src="https://img.shields.io/badge/Architecture-x64-555" alt="x64"></p>
<p align="center"><a href="#features">Features</a> · <a href="#how-to-use">How to use</a> · <a href="#build-and-run">Build</a> · <a href="#release-history">Release history</a></p>

## Features

- **Radial conversion menu** — select a target format directly during a Windows file drag.
- **Broad format support** — convert images, audio, video, documents, PDFs and archives.
- **Batch conversion** — process multiple files or package them together.
- **Native Windows integration** — WPF interface, system tray, Win32 keyboard hooks and OLE drag-and-drop.
- **Local processing** — conversion runs on your computer using the applicable installed codecs and tools.

## How to use
Halo is a native .NET 8 WPF file converter for Windows 10 and 11 x64. Hold Caps Lock while dragging a file to open the golden ring. Hover a format and release Caps Lock while keeping the mouse button down. Continue the same drag to your destination and release the mouse there. Halo hands off the finished file as soon as it is ready. If Windows cannot complete the drop, Halo saves the converted file beside the original with a unique name. Halo runs from the notification area. Use **Exit** on its tray menu to close it.

Drag several files together to copy them into a folder or package them as ZIP, 7Z, TAR, or TAR.GZ. For an image selection, choose any image format the whole group supports to get one converted file per source in **New Halo Folder**. Halo copies images already in the chosen format, retains the original filenames before the extension, and adds numbers when names collide. Where supported, PDF puts the images on separate pages in the order received from Windows. A batch that cannot complete its drop is saved beside the first selected file. The outgoing drag uses the bundled animated pointer with the Windows icon for the output type underneath.

Start dragging the file before pressing Caps Lock. Halo gets the shortcut during the drag and opens the ring when Windows supplies a file. In an editable field, hold Caps Lock with the mouse released to dictate with Echogram. Windows handles ordinary Caps Lock presses when neither app claims them.

## Build and run

Install the x64 .NET 8 SDK. Open `Halo.sln` in Visual Studio with the .NET desktop development workload, or run these commands from the repository root.

```powershell
dotnet build Halo.sln
dotnet run --project Halo/Halo.csproj
dotnet run --project Halo.Checks/Halo.Checks.csproj
```

The default Debug build runs with an ImageSharp license warning when no key is configured. A Release build requires a valid Six Labors license. To configure one, set `SixLaborsLicenseFile` to the path of your `.lic` file or set `SixLaborsLicenseKey` in your local environment. The license is checked at build time. [Six Labors licensing](https://sixlabors.com/pricing/)

To publish a portable development build and launch it with `Start-Halo.cmd`, run the following command. After configuring a license, use `-c Release` for a Release publish.

```powershell
dotnet publish Halo/Halo.csproj -c Debug -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o artifacts/Halo-radial
```

## Tray icon and conversion dependencies

- Place the supplied `halo-tray.ico` in `Halo/Assets/` before building, or in an `Assets` folder beside a published `Halo.exe`. Halo draws a small golden ring in the tray when the custom icon is absent.
- Place a Windows x64 `ffmpeg.exe` in `Halo/` before building, beside the published `Halo.exe`, or on your Windows `PATH`. Halo checks beside the executable first. Audio and video conversions need FFmpeg. [FFmpeg downloads](https://ffmpeg.org/download.html)
- HEIC and HEIF inputs use the Windows HEIF Image and HEVC Video extensions. [Windows HEIF codec](https://learn.microsoft.com/en-us/windows/win32/wic/heif-codec)
- DOCX and PPTX PDF exports use LibreOffice. Halo checks `LibreOffice/program/soffice.com` beside `Halo.exe`, the standard Program Files locations, and `PATH`. [LibreOffice downloads](https://www.libreoffice.org/download/)

## Conversion formats

| Input | Output options |
| --- | --- |
| PNG, JPG, JPEG, WebP, BMP, GIF, TIFF, TIF, TGA, HEIC, HEIF | PNG, JPG, JPEG, WebP, BMP, GIF, TIFF, ICO, CUR, PDF |
| SVG | PNG, JPG, JPEG, WebP, BMP, TIFF, ICO, CUR, PDF |
| ICO, CUR | PNG, JPG, JPEG, WebP, BMP, ICO, CUR |
| MP4, MOV, MKV, WebM, AVI | MP4, WebM, MOV, MKV, animated GIF, MP3, WAV, FLAC, OGG, M4A, AAC |
| MP3, WAV, FLAC, OGG, M4A, AAC, WMA | MP3, WAV, FLAC, OGG, M4A, AAC |
| DOCX | TXT, Markdown, HTML, PDF |
| PPTX | PDF, TXT, Markdown |
| PDF | Tall PNG, numbered PNG pages, TXT, Markdown, HTML |
| TXT, MD, MARKDOWN, HTML, HTM | TXT, Markdown, HTML, PY, BAT, JSON |
| Source and data files, including PY, BAT, CMD, PS1, JS, TS, JSON, YAML, XML, CSV, and TOML | TXT, Markdown, HTML |
| ZIP, 7Z, TAR, TAR.GZ, GZ, TGZ, RAR | ZIP, 7Z, TAR, TAR.GZ |

Halo hides the source extension. It treats JPG and JPEG as aliases and TGZ as an alias of TAR.GZ. Raster conversions use the first frame or page, and icon conversions use the largest source frame. The image limits are 100 MiB and 40 megapixels. JPEG uses a white background for transparency. ICO results contain transparent, proportionally padded 16, 32, 48, and 256 px PNG frames. CUR results contain one 32 px frame with a top-left hotspot.

Picture PDF exports put the image on one page at its original aspect ratio. For PDFs, **Tall PNG** stacks all pages into one image. **PNG Pages** saves one numbered PNG per page in **New Halo Folder**, for example `report-01.png`, `report-02.png`, and `report-03.png`. Numbering uses as many digits as the page count needs, with at least two digits. Both options work on scanned PDFs and selections of multiple PDFs. PNG renders at up to 150 DPI and scales large outputs down to fit a 40-megapixel canvas. SVG renders at its canvas size and uses embedded resources. Halo checks for extractable PDF text while you hold the file and shows TXT, Markdown, and HTML when it finds text. Image-only scans need OCR before they can use those text exports. Archive conversions carry file contents and directories between containers. Password-protected archives and archive links produce an inline error.

TXT to Markdown preserves the input text. Markdown to TXT removes formatting, and Markdown to HTML renders it. For source and data files, TXT preserves the original bytes, Markdown wraps the source in a fenced code block, and HTML displays it as escaped text.

PY, BAT, and JSON exports use the code or data already in the input. Halo can extract a single Markdown code fence or HTML preformatted code block labeled for the selected format. A single unlabeled code block also works. JSON export checks that the result is valid JSON.

Outputs are separate files in `%TEMP%\HaloConverter\<guid>\`. Dragging out a file refreshes its retention time. Halo purges its output folders once they are more than 30 minutes old during startup or exit.

## Manual Windows checklist

1. Start Halo twice. Check for one notification-area icon, no startup window or taskbar entry, and an **Exit**-only menu.
2. Drag a PNG from Explorer and hold Caps Lock. Check that Explorer keeps focus and keeps dragging. Halo should offer ICO, CUR, JPG, JPEG, WebP, and other valid formats while omitting PNG. Repeat with the Caps Lock toggle initially on and off. Its prior state should be preserved.
3. Hover ICO and release Caps Lock while holding the mouse button. Wait for conversion, then drag to Explorer and release the mouse once. The automated checks inspect the ICO directory and verify the cursor hotspot for CUR.
4. With FFmpeg available, drag an MP4 onto MP3 and drop the result into Explorer. Drag an MP3 next and confirm MP4 is absent. With FFmpeg unavailable, a media conversion should show **FFmpeg not found** for two seconds before closing.
5. Hold Caps Lock by itself and while dragging text or making an ordinary mouse selection. The ring should stay hidden. While dragging a file, try Esc or clicking outside the circle to dismiss the ring.

## Release history

| Snapshot | Date | Highlights |
| --- | --- | --- |
| Radial converter | December 4, 2026 | Expanded format support, batch conversion, PDF exports and native drag handoff. |
| Original image converter | December 2, 2026 | Initial tray-based image conversion and native Windows interaction. |

See [legacy/](legacy/) for the recovered original source and [VALIDATION.md](VALIDATION.md) for recorded engineering checks.
