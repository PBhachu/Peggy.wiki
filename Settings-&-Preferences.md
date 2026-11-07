You can open the Settings window at any time by selecting 'Peggy' from the top menu bar, then 'Settings...', or by pressing **⌘,** (Command-Comma) while the app is active. Settings also opens on its own, showing the Introduction, the very first time you launch Peggy.

The settings are split into four tabs. You can jump between them with **⌘1** to **⌘4**.

## Conversion Tab

### Default

These settings apply to every simple drop. Most can be overridden for a single conversion in the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window).

* **Conversion Format:** the format Peggy converts to. Choose JPEG (the default), PNG, HEIC or WEBP. For other formats, such as TIFF, BMP, GIF, PSD or AVIF, use the Advanced Conversion Window.

* **Output Folder:**
  * Same as Source (default): new files are saved right next to the originals.
  * Custom folder: all new files are saved to one folder you choose.

* **Delete Originals:**
  * OFF (default): the original files are left untouched.
  * ON: after a successful conversion, the original is moved to the Trash.

* **Include Subfolders:**
  * OFF (default): when you drop a folder, only the files at its top level are converted.
  * ON: files in all of its subfolders are converted too.

* **File Naming:**
  * OFF (default): the new file keeps the original name (for example **image.png** becomes **image.jpeg**).
  * ON: a template box appears where you can rename every converted file using placeholders such as the original name, a number, the date, or the image size. See [File Naming](https://github.com/PBhachu/Peggy/wiki/File-Naming) for the full list.

### Global

These apply everywhere in Peggy.

* **Convert All Frames:** applies to GIFs and videos.
  * ON (default): every frame is converted to its own image.
  * OFF: the file is converted to a single image instead.

* **JPEG File Extension:** choose whether JPEG files are saved as **.jpeg** (default) or **.jpg**. The files are identical either way. Only the name changes.

* **Auto-close Peggy:** when ON, Peggy quits by itself when a batch has finished.

## Advanced Tab

* **Open Advanced Window Every Time:**
  * OFF (default): conversions happen instantly using your default settings.
  * ON: the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window) appears every time you drop files.

* **Hotkey:** the keys to hold while dropping files to open the Advanced Conversion Window just for that drop. Choose any combination of **shift**, **ctrl**, **opt** and **cmd** (⌘ by default). This is greyed out while Open Advanced Window Every Time is on, because you don't need it.

* **Presets:** **Import Presets** and **Export Presets** let you back up your [presets](https://github.com/PBhachu/Peggy/wiki/Presets) or move them to another Mac.

## Notifications Tab

* **Notifications:** shows a notification when a batch finishes (for example, "Conversion complete"). This is OFF by default. The first time you turn it on, macOS may ask for permission. If notifications are switched off for Peggy in System Settings, Peggy will tell you and offer to open the right place.

* **Play Notification Sound:** plays a sound when a conversion finishes or fails. This is OFF by default, and the option appears once Notifications is on.

## Introduction Tab

A short guide to how Peggy works. You can also open it any time from **Help > Introduction**.
