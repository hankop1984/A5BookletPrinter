# A5 Booklet Printer

A single-file web tool that turns any PDF into a print-ready A5 booklet. Runs entirely in the browser — no upload, no install.

## How to use

1. Open `index.html` in any modern browser (or visit the live site).
2. Drop a PDF onto the page.
3. Pick a format:
   - **A5 booklet** — fold-in-half style (or cut in half). Two A5 pages on each side of an A4 landscape sheet. Print double-sided, fold the stack down the middle.
   - **A5 booklet 2-on-1** — two A5 booklets imposed on every A4 sheet. Cut every A4 down the middle to obtain two booklets.
4. Click **Generate Booklet PDF** and download the result.

The tool pads to a multiple of 4 pages automatically (blanks added at the end).

## How to print

- Double-sided printing with **flip on short edge**.
- 100 % scale — no shrink-to-fit.
- For long *A5 booklet* runs, fold each gathering of sheets together rather than the whole stack at once.
- For *A5 booklet 2-on-1*, cut every A4 down the middle after printing.

## How it works

The page-reordering algorithms are taken directly from the original `FormatStringPrint.exe` Windows tool that the Longchen Nyingtik Project has used for the past two decades. They were extracted by disassembling the .NET IL and reproduced verbatim in JavaScript:

- *A5 booklet* — `radioBooklet` branch. For *n* pages padded to a multiple of 4, with `half = n/2`, the order is built by walking a high pointer down from *n* and a low pointer up from 1, appending `[high, low, low+1, high-1]` each step.
- *A5 booklet 2-on-1* — `radioButtonA5` branch. For *n* padded to a multiple of 4, with `half = n/2`, the order is `[2i+1, 2i+half+1, 2i+half+2, 2i+2]` for *i* = 0 … *half/2*−1.

For an 8-page input the print strings are:

| Mode | Print string |
|---|---|
| A5 booklet | `8,1,2,7,6,3,4,5` |
| A5 booklet 2-on-1 | `1,5,6,2,3,7,8,4` |

Both modes lay the reordered pages two-up on A4 landscape, left and right halves.

## Privacy

Everything runs locally in the browser. The PDF never leaves your machine.

## Credits

Longchen Nyingtik Project · based on the original `FormatStringPrint` Windows tool.
Built with [pdf-lib](https://pdf-lib.js.org/).
