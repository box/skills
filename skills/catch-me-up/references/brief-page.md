# Catch-me-up brief page

Keep it to what reads in ninety seconds; it should print on one or two pages.

1. **Hero band (Navy):** wordmark **box**, "<Folder / hub name>: since <Mon, Oct 19>", "as of <time>", one-sentence headline ("Quiet week except the pricing deck: final version landed Thursday and has 4 open comments.").
2. **Three tiles:** Files changed · New files · Open comments and tasks (with "<n> overdue" under it). The accent goes on whichever holds the item ranked first, usually the comments and tasks tile.
3. **Look at these first:** 3–5 ranked cards: file name linked to Box, the reason in one line, who last modified it and when, and the key point with its citation. Open tasks and questions for the user are shown on the card.
4. **What changed:** a toggle between **By person** (each `modifiedBy` name, their files, count) and **By subfolder** (each subfolder, its changed files). Each file row: name (linked), new/updated chip, last modified by and when, comment and task counts. Collapse groups longer than 8 rows behind a working "Show <n> more".
5. **Key points:** the summary rewritten as short bullets per document, each with a numbered citation to the file.
6. **Open questions:** each with who asked, where (linked), and since when.
7. **Notes:** "Shows who last modified each file, not every edit." Plus any cap ("Looked at comments and tasks on the 15 most relevant files"), the timezone if UTC, any section that failed, and "Read from the file text (Box AI not used)" when that applies.
8. **Footer:** "Generated from your Box content · as of <time>".

**Nothing changed:** a calm page, not an error: "Nothing has changed in <folder> since <date>. The last update was <file> on <date>, by <name>." Use the most recent `modifiedAt` from the listing.
