# Halo validation

## Build and startup

The solution compiled on x64 Windows with .NET SDK 8.0.428. A self-contained Debug publish produced `artifacts/Halo-radial/Halo.exe`. The first instance stayed running without a main window, and a second instance exited with code 0. The project uses ImageSharp 4.1.4. Its Debug license warning is expected on a machine without a Six Labors key. The NuGet advisory restore completed without advisory warnings.

## Conversion checks

`Halo.Checks` passed directional routing, JPEG alias exclusion, state transitions, unique output paths, source preservation, corrupt inputs, cancellation, first-frame GIF input, every raster output, TGA decoding, and the 30-minute temp retention rule. Windows loaded all four generated ICO sizes and reported the top-left hotspot for CUR.

The same checks passed with the checksum-verified FFmpeg 9.1 Essentials Windows build and `ffprobe`. The tests inspected video codecs and all six audio extraction formats, verified that the video GIF contained multiple frames, and exercised the missing-FFmpeg error.

With the Windows HEIF and HEVC extensions installed, Halo converted the public libheif sample to JPG, PNG, and WebP and decoded the same sample through its `.heif` alias. [libheif sample](https://github.com/strukturag/libheif/blob/master/examples/example.heic)

## Extended format checks

The matrix tests verified the image, vector, icon, audio, video, document, and archive target lists. The extended tests checked SVG geometry and transparency, single-page image and SVG PDFs, styled DOCX text exports, PPTX slide order, and PDF text extraction. LibreOffice 26.8.3 exported a one-page DOCX and a two-slide PPTX. The image, SVG, DOCX, and both PPTX PDF pages were rendered with Poppler and visually inspected.

ZIP, 7Z, TAR, and TAR.GZ round trips preserved a nested Unicode filename, file contents, and an empty directory. The same checks covered the TGZ alias, raw GZIP, and a solid RAR input. [SharpCompress RAR fixture](https://github.com/adamhathcock/sharpcompress/blob/master/tests/TestArchives/Archives/Rar5.solid.rar)

```powershell
dotnet run --project Halo.Checks/Halo.Checks.csproj
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --media 'C:\path\to\ffmpeg.exe'
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --heic 'C:\path\to\photo.heic'
dotnet run --project Halo.Checks/Halo.Checks.csproj -- --formats 'C:\path\to\format-fixtures'
```

## Windows interaction checks

The Caps Lock routing checks cover an entire press claimed by a dictation hook, normal Windows Caps Lock, a drag taking priority over dictation, and release reaching a running dictation hook. A native test installed a competing keyboard hook after Halo and checked that a mouse drag restored Halo's position ahead of it.

A Windows desktop smoke test confirmed that Caps Lock alone, an ordinary mouse drag, and an OLE text drag left the ring hidden. It also checked foreground focus, edge clamping, circular outside-hit detection, and the PNG format nodes. In a cross-process OLE test, releasing Caps Lock over JPEG cancelled the original drag, converted its PNG, and offered the JPEG to a separate app without releasing the mouse. One final mouse release delivered the JPEG. A second test verified that releasing the mouse early leaves the converted file on the result card. The README checklist covers physical Caps Lock and Explorer.
