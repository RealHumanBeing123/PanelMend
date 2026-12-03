# PanelMend

PanelMend is a Windows-friendly image lettering and translation editor. It reads text from comic, manga, and other image pages, creates editable translation boxes, and provides tools to clean the original lettering before export.

The current project is a self-contained browser app. It runs in Microsoft Edge or Google Chrome on Windows and does not require an installer.

## Features

- **OCR and translation:** Uses OCR.space to read image text and MyMemory to translate it. Nearby aligned OCR lines are grouped into multiline text boxes. Repeated OCR lines and repeated phrases within a box are filtered.
- **Manual text editing:** Edit original and translated text, and copy the original OCR text to the clipboard for external review.
- **Image cleanup:** Automatic inpainting is off by default. Select white, black, or a nearby background sample for a text region. Use the drawing brush and eraser for detailed touch-ups.
- **Text box controls:** Move, rotate, and resize boxes from their sides or corners. Text can be fitted to the box and styled with fonts, emphasis, alignment, and black or white outlines.
- **Multiple pages and projects:** Load several images, reorder pages, and save projects in the browser for later editing.
- **Export:** Save a single page as PNG, JPG, or WebP. Export multiple pages together in a ZIP file.
- **Dark mode:** Switch between light and dark editor themes.
- **Undo and redo:** Revert text edits, box creation/deletion/movement/resizing/rotation, drawing, and erasing.

## Run on Windows

First method:
1. Download and open the .HTML file

Second method:
1. Clone or download this repository.
2. Open PowerShell in the project folder.
3. Start a local web server:

   ```powershell
   py -m http.server 8000
   ```

4. Open `http://localhost:8000/PanelMend.html` in Edge or Chrome.

Serving the app locally is recommended because browsers may restrict clipboard and cross-origin requests when an HTML file is opened directly from disk. You can also use a static web server such as the VS Code Live Server extension.

## Connect OCR and translation

1. Create an OCR.space API key.
2. In PanelMend, open **Settings** and enter the API key.
3. Choose the source and target languages, load a page, then select **Scan page & translate**.
4. Review the original OCR text and translation. Edit either field as needed before exporting.

The API key is stored in the current browser's local storage on this device.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `V` | Select tool |
| `B` | Drawing brush |
| `E` | Eraser |
| `T` | Create a text box |
| `I` | Toggle nearby-sample inpainting for the selected box |
| `0` | Turn inpainting off for the selected box |
| `Delete` or `Backspace` | Delete the selected text box |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Esc` | Exit drawing or erasing mode |

Text editing shortcuts apply while focus is in the Original text or Translated text field. Backspace and Delete remove a box when focus is outside an editable field.

A table showing my personal ratings of the 5 different vibecoded projects using this exact same premise on a scale of 1 to 5. 1 being the worst and 5 as the best. 

|               | [Bubble Translator (Lovable)](https://bubble-ink-translator.lovable.app)   | [InkShift (Bolt)](https://github.com/RealHumanBeing123/InkShift/) | [ReLetter (Base44)](https://reletter.base44.app)         |  Manga TransLation (QwenCode) | [PanelMend (Codex)](https://github.com/RealHumanBeing123/PanelMend/) | [PanelPolyglot (Claude)](https://github.com/RealHumanBeing123/PanelPolyglot) |
| :------------:|:-------------------:| :-------:|:----------------:|:------------------:|:------------------:|:------------------:|
| UI looks      | 4                   |    5     |        5         | 1                  | 5                  | 4                  |
| OCR detection | 5                   |    5     |        4         | 1                  | 5                  | 5                  |
| Text extraction | 5                 |    5     |        3         | 1                  | 5                  | 5                  |
| Translation   | 3                   |    4     |        2         | 1                  | 3                  | 3                  |
| Text editing  | 5                   |    5     |        4         | 1                  | 4                  | 5                  |
| Cleaning      | 4                   |    4     |        3         | 1                  | 5                  | 5                  |
| File formats  | 5                   |    5     |         5        | 5                  | 5                  | 5                  |
| Ease of use   | 5                   |    3     |         5        | 1                  | 4                  | 5                  |
| Misc Features | 3                   |    4     |         5        | 1                  | 2                  | 4                  |
| Set up        | 4                   |    4     |         5        | 1                  | 5                  | 4                  |
|Total          | 43/50               |   44/50  |       41/50      |     14/50          |  43/50             | 45/50              |

## Privacy and limitations

- Images are sent to OCR.space when you scan a page. Source text is sent to MyMemory for translation.
- Saved projects and images remain in this browser's local storage (IndexedDB) unless you export them.
- OCR grouping and duplicate filtering use text and layout heuristics. Review the detected text and box boundaries, especially when bubbles are close together or contain deliberately repeated phrases.
- Nearby-sample cleanup works best on simple backgrounds. Detailed artwork may need manual brush corrections.
- OCR and translation require an internet connection and may be subject to provider availability, limits, and terms. The current browser app does not include offline OCR or offline translation.
