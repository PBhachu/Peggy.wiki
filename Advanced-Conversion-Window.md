The Advanced Conversion Window gives you fine-grained control over each conversion. You can open it by:

1. Holding down your hotkey (**⌘** by default) while you drop your files. You can change the hotkey in **Settings > Advanced**.

2. Turning on **Open Advanced Window Every Time** in **Settings > Advanced**, so the window appears for every drop.

When you are happy, click **Convert** (or press **⌘Return**). Click **Cancel** (or press **Esc**) to close the window without converting anything. The window remembers the settings you used last time, and the **Reset** button puts everything back to your defaults. Changes you make in the window never change your Settings.

Here are the options available:

## Format

Choose the file type you want to create. The four most common are **JPEG**, **PNG**, **HEIC** and **WEBP**. **Original** keeps each file in its own format, which is handy for just resizing or compressing. **More...** adds **BMP**, **GIF**, **PSD**, **TIFF** and **AVIF**.

## Presets

The stacked-layers button next to the format lets you save the current settings as a preset and apply it later in one click. See [Presets](https://github.com/PBhachu/Peggy/wiki/Presets).

## Quality or Max Size

Next to the format is a control labelled **Quality**. Click its label to switch between the two ways of controlling file size:

* **Quality:** set a quality percentage (for example 80%). This is predictable and fast.

* **Max Size:** set a target file size in KB or MB (for example 500 KB). Peggy will try its best to hit that target, which is great for web uploads. If it can't reach the size, that file is skipped (and the notification tells you, if notifications are on).

Quality and Max Size apply to JPEG, HEIC and WEBP. Other formats don't have a quality setting.

## Resize Images

Choose how to change the dimensions of your images:

* **Percent:** scale the image by a percentage with the **Scale** slider (for example 50% for half-size). You can also type a value.

* **Pixels:** set an exact size.
  * With the lock closed, the image is resized and keeps its proportions. Pick **Width**, **Height** or **Long Edge** and type the size in pixels.
  * Click the lock to open it, and you can set both **W** and **H**. The image is then cropped to exactly that size.

When you drop a single image, an estimate of the new file size is shown at the bottom left. It isn't available for several files at once, folders, PDFs, GIFs or videos.

## Output Folder

This is the same setting as in the main **Settings** window, but it lets you override your default for just this batch.

## The Bottom Row

* **Metadata:** keep or remove the information stored in the image, such as camera details and location. When it is crossed out, the metadata is removed. Available for JPEG, HEIC, WEBP, TIFF and Original.

* **File Naming** (the text-cursor button): turn on renaming for this batch and open the template editor. It starts from your Settings default, and any changes stay in this window. See [File Naming](https://github.com/PBhachu/Peggy/wiki/File-Naming). Click the button again to turn naming off.

* **Include Subfolders:** appears when you drop a folder. Turn it on to include the subfolders for this batch.

* **Delete Originals:** move the originals to the Trash after converting.

* **Reset** (the circular arrow, or **⌘R**): put everything back to the defaults.

## Using the Keyboard

See [Keyboard Shortcuts](https://github.com/PBhachu/Peggy/wiki/Keyboard-Shortcuts) for all the shortcuts, including the arrow keys for nudging numbers.
