## What do I need to run Peggy?

A Mac running macOS 14.6 (Sonoma) or newer. Peggy runs on both Apple silicon and Intel Macs.

## How do I update Peggy?

Peggy has a built-in updater. Just click 'Peggy' in the menu bar and select Check for Updates.... You don't need to download anything manually.

## What can Peggy convert from?

Peggy can read most files you can throw at it, including:

* PNG

* JPEG

* HEIC / HEIF

* Pro RAW formats (e.g., .dng, .cr2, .nef, .arw)

* TIFF

* GIF (including animated GIFs)

* BMP

* WEBP

* SVG

* Multi-page PDFs (each page becomes a separate image)

* Videos (each frame becomes a separate image, or a single image if you turn off Convert All Frames)

* Adobe Illustrator files that were saved with 'Create PDF Compatible File' turned on

* ...and many more.

## What can Peggy convert to?

In **Settings > Conversion**, you can choose JPEG (the default), PNG, HEIC or WEBP as your everyday format.

In the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window) you can also choose:

* Original (keeps each file's own format, for resizing or compressing)

* TIFF

* BMP

* GIF

* PSD

* AVIF

## Why is my file called .jpeg and not .jpg?

Peggy saves JPEGs as **.jpeg** by default. To use **.jpg** instead, change **JPEG File Extension** in **Settings > Conversion**. The files are identical either way.

## How do I rename my converted files?

Turn on **File Naming** in **Settings > Conversion**. See [File Naming](https://github.com/PBhachu/Peggy/wiki/File-Naming).

## Can I change the default format?

Yes. Choose **Conversion Format** in **Settings > Conversion**.

## How do I convert a folder and everything inside it?

Turn on **Include Subfolders** in **Settings > Conversion** and drop the folder onto Peggy. See [How to Use](https://github.com/PBhachu/Peggy/wiki/Usage).

## How do I undo a conversion?

Right-click the Peggy icon in your Dock and choose **Undo Last Conversion**. The new files go to the Trash, and any originals Peggy moved to the Trash are put back.

## Why does macOS ask about notifications?

Notifications are off by default. When you turn them on in **Settings > Notifications**, macOS may ask whether Peggy can send them. If you said no, Peggy shows a message and takes you to the right place in System Settings to turn them on.

## Where are my presets stored?

Only on your Mac, in **~/Library/Application Support/Peggy/presets.json**. You can back them up or move them with **Settings > Advanced > Export Presets / Import Presets**. See [Presets](https://github.com/PBhachu/Peggy/wiki/Presets).

## Will Peggy overwrite my files?

No. If a file with the same name already exists, Peggy adds a number, like **image(1).jpeg**. The only time an original changes is when you choose Delete Originals, and then it goes to the Trash, not deleted for good.

## Why is it called Peggy?

It's a play on the name 'JPEGgy' - a lightweight app that makes JPEGs.
