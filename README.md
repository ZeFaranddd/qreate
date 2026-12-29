# QReate

Your link, your style, ready to scan.

QReate is a free QR code maker that lets you design codes with your own shapes, colors, and logo. It runs in your browser, with no account needed.

**Try it:** https://make-qreate.vercel.app/

## Getting started

1. Type or paste a link or any text into the field. The preview updates as you type.
2. Style your code with **Shape**, **Eyes**, **Color**, and **Logo**. You can also click a part of the QR code to edit it.
3. Scan the preview with your phone to make sure it works.
4. Select **Download PNG**, or open **Export** for more options.

While the field is empty, the code points to https://make-qreate.vercel.app/ and the field is marked "Default". Replace it with your own content before downloading.

## Features

### Shape and eyes

- Six module styles: Square, Rounded, Dots, Rows, Columns, and Liquid.
- Adjustable dot size for Dots, Rows, and Columns.
- Eye shapes: match the module style, square, rounded, or circle.
- A separate color for the eyes, if you want one.

### Color

- Solid, linear, radial, angular, diamond, or image fills.
- Gradient editor with color stops you can add, move, reverse, and remove, plus ready-made presets.
- Built-in color picker with quick picks from your logo and the page theme.
- Opacity control and an optional background color. The background is transparent by default.
- Preview your code on white, transparent, or dark surfaces.

### Logo

- Upload, drag and drop, or paste an image to place it in the center.
- The space around the logo can follow its shape or stay boxed.
- When following the shape, choose whether the QR pattern stays out of the logo or may fill its gaps.
- Adjustable logo size and padding.
- **Colors from your logo:** apply your logo's colors to the code as a solid color, a gradient, or accent eyes. Colors that are too light are darkened to help scanning.

### Export

- PNG at 512, 1024, 2048, or 4096 px.
- SVG with clean geometry for design tools: merged outlines, anchor points only where the shape turns, and four-point circles.
- Copy the image to your clipboard.
- Type your own file name, or pick a suggestion. The automatic name stays short:
  - For a link, the domain plus the last page, such as `qr-apps-ft-ugm-ac-id-kerjapraktik`. Links ending in an ID or a query keep only the domain.
  - For text, the first few words.

### Extras

- Five page themes. The QReate logo and tab icon change color to match.
- **Shuffle** rolls the dice and gives you a new combination of style and colors.
- Undo, redo, and reset.
- Your design is saved automatically in the same browser.
- Layouts for desktop and for phones held upright or sideways.
- On a phone, swipe the QR code to change its module style, tap the theme dot to switch page themes, and tap the scan status for details. With the phone upright, pull the panel header down to close it.

## Keyboard shortcuts

| Keys                                  | Action                          |
| ------------------------------------- | ------------------------------- |
| Ctrl/Cmd + Z                          | Undo                            |
| Ctrl/Cmd + Shift + Z, or Ctrl/Cmd + Y | Redo                            |
| Esc                                   | Close the color picker or panel |

Undo and redo shortcuts are inactive while you are typing in a text field.

## Tips for a code that scans

- Keep strong contrast between the code and its background. Dark on light works best.
- Keep the logo reasonably small.
- Shorter content produces a simpler code that is easier to scan.
- A transparent code with dark colors will be hard to read on a dark surface.
- Always test the final file on a real phone before printing or sharing it.

The scan status under the preview ("scan-ready", "test scan first", or "hard to scan") is an estimate, not a guarantee.

## Limits

A code can hold up to 1,273 bytes of text. Emoji and non-Latin characters take up more than one byte each.

## Privacy

Your text and images are processed on your device and are not uploaded by QReate. Your design is stored in your browser's local storage, and you can clear it by removing the site data. The page loads its QR library from cdnjs and its fonts from Google Fonts.

## Requirements

A modern browser with JavaScript enabled. Copying the image to the clipboard depends on your browser's support.
