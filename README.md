# Offline Helpers

Check a supplier catalog, rename product photos or prepare a class report. Each free tool opens with sample data. Your files stay in your browser. No sign-in required.

| Task | Try the example | Download for offline use |
| --- | --- | --- |
| Compare order quantities with available stock | [Order Check](https://pankov-d.github.io/order-check/) | [Order-Check.html](https://github.com/pankov-d/pankov-d.github.io/releases/download/order-check-v1.0.0/Order-Check.html) |
| Rename product photos using two spreadsheet columns | [SKU Photo Rename](https://pankov-d.github.io/sku-rename/) | [SKU-Photo-Rename.html](https://github.com/pankov-d/pankov-d.github.io/releases/download/sku-photo-rename-v1.0.0/SKU-Photo-Rename.html) |
| Check product codes against image filenames | [SKU Photo Check](https://pankov-d.github.io/sku-check/) | [SKU-Photo-Check.html](https://github.com/pankov-d/pankov-d.github.io/releases/download/spreadsheet-tools-v1.0.0/SKU-Photo-Check.html) |
| Calculate attendance and export a class report | [Lesson Tally](https://pankov-d.github.io/attendance/) | [Lesson-Tally.html](https://github.com/pankov-d/pankov-d.github.io/releases/download/spreadsheet-tools-v1.0.0/Lesson-Tally.html) |
| Remove repeated or excluded numeric IDs and split a CSV | [ID Sieve](https://pankov-d.github.io/id-sieve/) | [ID-Sieve.html](https://github.com/pankov-d/pankov-d.github.io/releases/download/spreadsheet-tools-v1.0.0/ID-Sieve.html) |

Open a downloaded HTML file in your desktop browser. Save your output before closing the tab. Find version details in [Releases](https://github.com/pankov-d/pankov-d.github.io/releases).

## Check an order before sending it

[Open the 30-line order](https://pankov-d.github.io/order-check/). Lines 1 and 7 ask for the same SKU. Combine the two quantities, reduce two orders to available stock and omit two items that cannot be filled. Choose **Download Excel** to see 26 SKUs on the Order sheet and all 28 decisions on the Review sheet.

Select **Use my data** to clear the example. For each list, copy two columns without a header from a spreadsheet, SKU followed by whole units. Use one stock row per SKU and up to 2,000 rows per list. The comparison uses the quantities you paste. It does not reserve stock.

## Keep the first order across Excel sheets

[Compare the two source workbooks with the combined result](https://pankov-d.github.io/first-row/). The example keeps IDs such as `0012` and `12` separate. Find a changed quantity, an ambiguous date and a missing ID in the audit sheet. All ten rows are fictional.

## Rename local photos from a spreadsheet

[Open SKU Photo Rename](https://pankov-d.github.io/sku-rename/), select **Check pairs**, then **Download ZIP**. Three sample pictures become `MUG-08.png`, `00192.png` and `LAMP-12.png`. The Excel report pairs the new paths with the original filenames.

Choose your own photos and paste two columns without a header. Put the SKU first and the exact original filename second. Select **Check pairs**, confirm the photos, then **Download ZIP**. Duplicate codes and missing files must be fixed first. Use up to 200 JPG, PNG or WebP files totaling 64 MiB. Copies keep their original metadata, including any location data.

The app runs locally. Choose **Save offline copy** to keep a standalone HTML file. It requires separate image files and a list of pairs. It cannot extract images from scanned pages.

### Multiple photos for one SKU

A brand and a store each choose three photos. [Compare the two lists in a sample CSV](https://pankov-d.github.io/sku-rename/sample-picks.csv). Only frames 0141 and 0143 have a 1 in both columns. The [filtered TXT](https://pankov-d.github.io/sku-rename/shared-originals.txt) lists the two RAW paths to edit. Both examples come from a fictional shoot in [PickLedger](https://pankov-d.github.io/offline-helpers/picks/). Matching one list is free. Comparing lists and exporting reports requires Pro ($19).

Keep the frame names when exporting the edited JPGs. [Use the numbered pairs in SKU Photo Rename](https://pankov-d.github.io/sku-rename/#gallery) to make `00192-1.jpg` and `00192-2.jpg`. The catalog still has one product, `00192`.

## Find swapped product images by SKU

[Try the supplier CSV walkthrough](https://pankov-d.github.io/catalog-check/). Merge two catalogs with different column orders, check five photo assignments and trace a missing image to its source line. The free offline kit includes the two tools, sample files, merged CSV and Excel report.

Two images can be in the right folder and still be assigned to the wrong products. Open [SKU Photo Check](https://pankov-d.github.io/sku-check/) and choose **Check row by row**. The first two rows in the example show the swap.

| SKU | Assigned image | Result |
| --- | --- | --- |
| `CUP-08` | `CUP-09.jpg` | Review. The filename matches CUP-09. |
| `CUP-09` | `CUP-08.jpg` | Review. The filename matches CUP-08. |
| `BOWL-01` | `BOWL-01_2.jpg` | Matched as a numbered view. |
| `JAR-22` | Empty cell | Missing |
| `00192` | `00192.webp` | Matched, including the leading zeros. |

For your own sheet, copy two adjacent columns without headers, SKU first and filename second. Paste up to 10,000 rows, choose **Check photos**, then **Download Excel**. The report includes row numbers to help you find each problem in the pasted range.

Use this check when filenames follow the SKU. It compares names only. It never opens image links or inspects pixels. Keep private links out of the sheet.

## Calculate attendance and engagement by student

Open [Lesson Tally](https://pankov-d.github.io/attendance/) and find **L02** in the student breakdown. This student attended three of four lessons and scored 3, 4 and 5.

| How to count the missed lesson | Attendance | Mean engagement |
| --- | --- | --- |
| Exclude it from the mean | 75.0% | 4.00 |
| Select **Count absences as zero engagement** | 75.0% | 3.00 |

Choose **Sample CSV** for a template. Include the headers `Student`, `Lesson`, `Attendance` and `Engagement`. Record each absence explicitly. An excused lesson is excluded from both calculations. **Download Excel** saves a workbook with a summary and notes.

### Why is class attendance 80% when one student attended 50% and the other 100%?

In this [six-row register](https://pankov-d.github.io/attendance/three-lessons.csv), A01 attended one lesson out of two after an excused absence. B02 attended all three. Counting the five eligible records gives four attendances, or 80%. Averaging the two percentages gives each student equal weight and produces 75%.

Open the CSV in [Lesson Tally](https://pankov-d.github.io/attendance/#excused-example). Compare row 4 in the [rated lessons workbook](https://pankov-d.github.io/attendance/rated-only.xlsx) and the [workbook counting one absence as zero](https://pankov-d.github.io/attendance/absence-zero.xlsx). Engagement changes from 4.00 to 3.20. Both workbooks use fictional student codes.

For paid workshops, [check a student's outstanding balance in ClassRelay](https://pankov-d.github.io/offline-helpers/classes/#workshop-example). Two $60 payments cover half of a $240 seat. The free register handles one class of up to eight students per session. The optional $24 edition saves projects and exports payment and enrollment reports.

## Remove duplicate IDs and split a CSV

Open [ID Sieve](https://pankov-d.github.io/id-sieve/). The example starts with eight rows. It keeps both `00123` and `123`, removes a second `00123`, excludes `00481` and flags `48X` as invalid. Select **Skipped** for the reasons and original line numbers.

Set **IDs per CSV** to 2. The ZIP contains three files with two, two and one ID respectively. Import the column as text to preserve leading zeros in a spreadsheet. Only the first field is processed. Use up to 20 UTF-8 files, 100,000 data rows and 8 MiB total, including any exclusion list.

## More tools

- [SheetStitch](https://pankov-d.github.io/offline-helpers/merge/) combines CSV files by column name.
- [PickLedger](https://pankov-d.github.io/offline-helpers/picks/) matches client selections to original photo filenames.
- [ClassRelay](https://pankov-d.github.io/offline-helpers/classes/) tracks enrollment and payment balances.
- [Handoff Sheet](https://pankov-d.github.io/handoff-sheet/) turns an n8n workflow export into a printable setup guide.

[Browse all 15 free tools](https://pankov-d.github.io/). Some have optional paid editions.
