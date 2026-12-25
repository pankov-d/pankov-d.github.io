# Offline Helpers

Check a spreadsheet before importing a product catalog or sharing a class report. Both tools below open with fictional data. You can try the examples, download an Excel report and save a standalone HTML copy for offline use. They run in your browser without an account or a file upload.

## Find swapped product images by SKU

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

## More tools

- [SheetStitch](https://pankov-d.github.io/offline-helpers/merge/) combines CSV files by column name.
- [PickLedger](https://pankov-d.github.io/offline-helpers/picks/) matches client selections to original photo filenames.
- [ClassRelay](https://pankov-d.github.io/offline-helpers/classes/) tracks enrollment and payment balances.
- [Handoff Sheet](https://pankov-d.github.io/handoff-sheet/) turns an n8n workflow export into a printable setup guide.

[Browse all twelve free tools](https://pankov-d.github.io/). Some have optional paid editions.
