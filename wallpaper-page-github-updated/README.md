# Wallpaper Page

A small Windows 10 desktop app for organizing wallpaper collections and applying an image as your desktop background.

## Features

- Create local wallpaper collections and import JPG, PNG, BMP, GIF and TIFF images.
- Search for images in your browser.
- Open **Our picks / Наш выбор** for 75 different seeded landscape and nature photos. The app downloads them to a local cache when the tab is opened. Each card can add the image to a collection or apply it as the desktop wallpaper.
- Switch Russian and English with the visible `EN / RU` button. English is the default on a new install; the choice is saved locally.
- A Support tab with a Telegram link to @B1dddet.\n- Dark interface, rounded controls, and window minimize, maximize, and close buttons.

## Download

Download `Wallpaper Page.exe` from the repository or its Releases page. Windows may show a SmartScreen notice because the app is not code-signed.

## Build on Windows

Open Command Prompt in this folder and run:

```bat
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /platform:anycpu /reference:System.Windows.Forms.dll /reference:System.Drawing.dll /reference:Microsoft.VisualBasic.dll /win32icon:WallpaperPage.ico /out:Wallpaper Page.exe WallpaperPage.cs
```

GitHub Actions builds the executable on pushes to `main` or `master` and on manual runs. The build artifact is named `Wallpaper-Page-Windows`.

## Data and privacy

Collections and imported images are stored under `%LOCALAPPDATA%\Wallpaper Page\Collections`; curated images are cached under `%LOCALAPPDATA%\Wallpaper Page\Featured`. The app opens Bing for image search and Lorem Picsum image URLs for the featured wallpaper section. It does not upload collection images.

## Image sources

- [Misty pine forest — Unsplash](https://unsplash.com/photos/OYFHT4X5isg)
- [Minimalist mountain silhouettes — Unsplash](https://unsplash.com/s/photos/minimalist-mountain)
- [Foggy mountain range — Unsplash](https://unsplash.com/photos/a-view-of-a-mountain-range-in-the-fog-rQVOlHFFLzs)
- [Teal mountain layers — Unsplash](https://unsplash.com/photos/a-view-of-a-mountain-range-in-the-fog-rQVOlHFFLzs)

## License

MIT. See [LICENSE](LICENSE).




