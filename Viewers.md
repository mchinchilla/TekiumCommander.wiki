**English** · [Español](Visores)

# Viewers

Press **F3** (or click **F3 View**) on a file to look at it without leaving TekiumCommander. The file opens in a window
of its own; the main window stays usable, and you can keep several viewers open. **Esc**, **F3** or **F10** closes a
viewer.

Viewers work the same on your disk, inside an archive and on an SFTP server. They read only what they need, so a large
file shows up quickly even over a slow connection.

The right viewer is picked by looking at the file's content, not only its name: a text file opens as text whatever it is
called, and a binary file is never shown as garbage because its name ends in `.txt`. If no viewer recognizes a file,
the app says "No installed viewer can show this file."

All viewers are listed with their keys in [Keyboard shortcuts](Keyboard-Shortcuts#viewers).

## Text

Any text file: source code, configuration, logs, `Makefile`, `.env`, files without an extension…

- Encodings: UTF-8, UTF-16 and UTF-32 (with or without a byte order mark for UTF-16), and older files in Windows-1252.
- A large file shows its first screen right away, without being read whole. The footer shows the encoding, the size and
  the number of lines ("12,000 lines so far" while it is still counting).
- Scroll with the arrows, Page Up/Page Down or Space, Home/End. Ctrl+←/→ scrolls sideways faster.

An `.svg` file opens as text.

## Images

PNG, JPEG, GIF, BMP, WebP and ICO.

- The image opens fitted to the window, upright (a photo's rotation is applied), and never enlarged beyond its own size.
- **+** and **−**, or Ctrl+mouse wheel (⌘ on macOS): zoom from 5 % to 1600 %. **0**: fit to the window. **1**: actual
  size. Arrows and the wheel move around.
- The footer shows the format, the original size in pixels, the file size and the zoom.
- An animated GIF shows its first frame. An image too large to show safely says so, with its size.

TIFF, HEIC, AVIF and PSD are not supported.

## PDF

PDF documents, drawn with PDFium, the engine used by Chrome.

- Pages are shown one below the other, fitted to the window's width. "Page 3 of 12" shows where you are.
- Page Down or Space: next page. Page Up: previous page. **0**: fit to width. **1**: actual size. **+**/**−** or
  Ctrl+wheel: zoom.
- Password-protected PDFs and PDFs larger than 512 MB cannot be opened yet. Searching and selecting text are not
  available yet.

## Word documents (.docx)

Formatted text reflowed to the width of the window: headings, paragraphs, lists, tables, pictures, bold, italics and
colors.

- **+**/**−**: zoom from 50 % to 300 %. **0** or **1**: 100 %.
- You can select and copy text within a paragraph.
- A picture that cannot be shown appears as a placeholder labelled "Picture that cannot be shown".
- Not shown: page layout, headers and footers, footnotes and endnotes, comments. The text uses the app's own font,
  not the document's.
- Old `.doc` files and password-protected documents cannot be opened.

## Markdown (.md)

Markdown files shown formatted, in the same window as Word documents: headings, bold, italics, strikethrough, code,
links, lists and task lists, quotes, GitHub alerts (`> [!NOTE]`), tables with their alignment, code blocks and
horizontal rules.

- Recognized names: `.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`, `.mdwn`, `.mdtxt` and `.mdtext`, up to 4 MB. A
  larger file, or an `.mdx`, opens in the text viewer.
- Keys and zoom as for Word documents: **+**/**−** from 50 % to 300 %, **0** or **1** for 100 %.
- **Pictures** are shown when they sit next to the document (`img/logo.png`, `../a.png`): on your disk, inside an
  archive or on the server. Pictures from the web are never downloaded, and SVG pictures are not shown; their
  description appears instead.
- **Links** are shown in blue but do not open.
- HTML in the document shows its text, without its tags.
- Not shown: syntax highlighting, footnotes, formulas and diagrams (Mermaid).
- To see the Markdown source, open the file in its application with Enter.

## Workbooks (.xlsx)

Excel workbooks as sheets, one tab per visible sheet at the bottom of the window.

- Every value is formatted as the workbook says (dates, currencies, percentages, decimals) and in your region's format.
  `TRUE` and `FALSE` appear in your language.
- Formulas show their last saved result.
- Arrows, Tab and Shift+Tab move the selected cell; Page Up/Page Down one screen; Ctrl+Page Up/Page Down change sheet;
  Ctrl+Home and Ctrl+End go to the first cell and the last one with content. Ctrl+C (⌘C) copies the selected cell's
  value as shown.
- The footer shows the cell's address and its full value, the format, the file size and the zoom.
- Very large workbooks are cut after 4 million cells; the viewer says so ("Only the first … rows are shown").
- Not shown: charts, pictures and shapes, conditional formatting, comments.
- Old `.xls`, `.xlsb` and password-protected workbooks cannot be opened.

## Presentations (.pptx)

PowerPoint presentations slide by slide, with their theme, backgrounds, shapes, text, tables and pictures.

- Page Down or Space: next slide. Page Up: previous slide. **0**: fit to the window. **1**: actual size. **+**/**−** or
  Ctrl+wheel: zoom.
- "Slide 2 of 10" shows where you are; hidden slides are marked **Hidden**.
- The speaker's notes, if any, appear in a **Notes** pane below the slide.
- Charts, diagrams, video or audio and embedded objects appear as a labelled box. Animations and transitions are not
  played.
- Old `.ppt` files and password-protected presentations cannot be opened.
