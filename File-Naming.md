By default, Peggy gives a converted file the same name as the original (**image.png** becomes **image.jpeg**). File Naming lets you choose a new name for converted files, using placeholders that Peggy fills in for each file.

## Turning it on

* **For every conversion:** turn on **File Naming** in **Settings > Conversion**. A template box appears below it.

* **For one batch:** in the [Advanced Conversion Window](https://github.com/PBhachu/Peggy/wiki/Advanced-Conversion-Window), click the File Naming button (the text-cursor icon, next to Delete Originals). It starts from your Settings default, and changes you make there don't affect Settings. File Naming is also saved in [presets](https://github.com/PBhachu/Peggy/wiki/Presets).

When File Naming is on, the default template is **$&_converted**, which turns **image.png** into **image_converted.jpeg**. If you change the template, Peggy remembers it, even if you switch File Naming off and on again.

## The template box

Type your own text, and add placeholders by typing them or clicking a button underneath. Buttons add the placeholder to the end of the text. Under the buttons, a sample file name shows what your template produces.

The small buttons at the end of the box clear the text, or reset it to **$&_converted**.

## Placeholders

| Button | Placeholder | What it becomes |
|---|---|---|
| Original | `$&` | The original file name, without its extension |
| Index ↑ | `$n`, `$nn`, `$nnn` | A number counting up through the batch: 0, 1, 2... The number of letters sets the digits, so `$nn` gives 00, 01, 02 |
| ↓ | `$N`, `$NN`, `$NNN` | A number counting down to 0 through the batch |
| Date > Today | `$today` | Today's date |
| Date > Created | `$created` | The date the original was created |
| Date > Modified | `$modified` | The date the original was last modified |
| Width | `$w` | The width of the new image in pixels |
| Height | `$h` | The height of the new image in pixels |
| Quality | `$q` | The quality percentage (for example 80). It is 100 for simple drops, and blank for formats with no quality setting or when you use Max Size |

The **Date** button also lets you choose how dates are written: **dd.mm.yyyy**, **yyyy-mm-dd** or **Localized** (the style of your Mac's region).

## Examples

| Template | Result for **holiday.png** |
|---|---|
| `$&_converted` | holiday_converted.jpeg |
| `$&` | holiday.jpeg |
| `$nn_$&` | 00_holiday.jpeg |
| `Trip_$today_$nn` | Trip_07.11.2026_00.jpeg |
| `$&_$wx$h` | holiday_1200x800.jpeg |

## Good to know

* The file extension is added for you. Don't type one.

* The characters **/** and **:** can't be used in file names, so Peggy removes them. Templates are limited to 120 characters.

* If the template ends up empty, Peggy uses the original name.

* Numbers count through the files in a drop, starting at 0. If a file in the batch is skipped, for example because it is already in the target format, its number is skipped too.

* If a file with the new name already exists, Peggy adds a number, like **name(1).jpeg**, and never overwrites anything.

* **PDFs, GIFs and videos:** if the source creates several images, the folder Peggy makes uses your template, and each image gets **_1**, **_2** and so on added to the end.
