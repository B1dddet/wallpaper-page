# Wallpaper Page

A small Windows 10 desktop app for organizing wallpaper collections and applying an image as your desktop background.

## Features

- Create local wallpaper collections.
- Import JPG, PNG, BMP, GIF and TIFF images.
- Search for images in your browser.
- Apply a saved image as your Windows wallpaper.
- Switch the interface between Russian and English with the `RU` / `EN` button.
- Dark interface with rounded controls.

## Download

Download `Wallpaper-Page.exe` from the repository's Releases page, or use the executable in the repository root. Windows may show a SmartScreen notice because the app is not code-signed.

## Build on Windows

The source uses Windows Forms and the .NET Framework compiler included with Windows. Open Command Prompt in this folder and run:

```bat
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /platform:anycpu /reference:System.Windows.Forms.dll /reference:System.Drawing.dll /reference:Microsoft.VisualBasic.dll /win32icon:WallpaperPage.ico /out:Wallpaper-Page.exe WallpaperPage.cs
```

The output file is `Wallpaper-Page.exe`.

## Data and privacy

Collections and imported images are stored locally under `%LOCALAPPDATA%\Wallpaper Page\Collections`. Image search opens Bing in the browser. The app does not upload collection images.

## License

MIT. See [LICENSE](LICENSE).
