Peggy is designed to be simple and live in your Dock. It needs macOS 14.6 (Sonoma) or newer.

## 1. The Simple Drop

The primary way to use Peggy is by drag-and-drop.

1. Drag any supported file (images, PDFs, GIFs or videos) from Finder.

2. Drop it onto the Peggy icon in your Dock.

3. Peggy will instantly convert the file based on your settings.

By default, Peggy creates a JPEG and saves it in the same folder as the original (for example, **image.png** becomes **image.jpeg**). You can change the default format, the file extension (**.jpeg** or **.jpg**), the output folder and the file name in [Settings](https://github.com/PBhachu/Peggy/wiki/Settings-&-Preferences).

If a file with the same name already exists, Peggy never overwrites it. It adds a number instead, like **image(1).jpeg**.

## 2. Dropping Folders

You can also drop an entire folder onto the Peggy icon. The app will find and convert all supported images inside that folder.

### Include Subfolders

By default, Peggy only converts the files at the top level of the folder you drop.

To convert everything in the subfolders as well, turn on **Include Subfolders** in **Settings > Conversion**. If you use the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window), you can also switch it on for just that drop.

## 3. Multi-Page and Multi-Frame Files

* **PDFs:** each page becomes its own image, saved in a new folder named after the PDF (**document_1.jpeg**, **document_2.jpeg**, and so on). A single-page PDF just creates one image.

* **GIFs and videos:** by default every frame becomes its own image in a new folder. If you would rather get a single image, turn off **Convert All Frames** in **Settings > Conversion**.

## 4. Need More Control?

To choose the format, quality, size and more for a single conversion, use the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window). Hold your hotkey (⌘ by default) while you drop your files, or turn on **Open Advanced Window Every Time** in **Settings > Advanced**.

## 5. Cancel or Undo

Right-click the Peggy icon in your Dock:

* **Cancel Conversion** stops a conversion that is in progress.

* **Undo Last Conversion** moves the files from your last conversion to the Trash and puts back any originals Peggy moved to the Trash.