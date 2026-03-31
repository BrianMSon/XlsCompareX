# XlsCompareX

`XlsCompareX` is a Windows desktop tool for comparing two Excel or delimited text files side by side and reviewing their differences quickly.

## Screenshot

![XlsCompareX Screenshot](images/screenshot.png)

## Overview

- Compare `Source` and `Target` files
- Detect missing sheets and cell value differences
- Review both files in synchronized preview grids
- Filter the difference list and export results to CSV
- Compare a locally modified file with its previous git version

## Supported Formats

- `.xls`
- `.xlsx`
- `.xlsm`
- `.xltx`
- `.xltm`
- `.csv`
- `.tsv`

`csv` and `tsv` files are treated as a single-table comparison.

## Main Features

- Select files with `Browse...` or by drag and drop
- Drop two files at once to fill `Source` and `Target` automatically
- Block duplicate file selection for `Source` and `Target`
- Select preview sheets independently for `Source Preview` and `Target Preview`
- Highlight different cells in both preview grids
- Double-click a row in `Differences` to jump to the same cell in preview
- Double-click a preview cell to align the opposite preview to the same area
- Use `Auto Fit` to resize both preview grids based on content
- Export the currently visible differences with `Export CSV`
- Use `Git Prev` to compare the current working file with its `HEAD` version

## Quick Start

For a release package:

1. Extract the archive.
2. Run `XlsCompareX.exe`.

## Basic Usage

1. Select a `Source` file and a `Target` file.
2. Adjust `Trim leading and trailing spaces` and `Ignore case` if needed.
3. Click `Compare`.
4. Review the preview grids and the `Differences` list.
5. Use `Export CSV` if you want to save the current result set.

## Git Prev

`Git Prev` compares the currently selected file against its previous committed git version.

Requirements:

- The file must be inside a git repository.
- The file must already be tracked by git.
- The file must contain local modifications.
- A committed `HEAD` version must exist.

When used:

- `Source` = git `HEAD` version
- `Target` = current local file

## Comparison Rules

- Excel files are compared by sheet name.
- If either side is `csv` or `tsv`, the comparison runs in single-table mode.
- Cell values are compared by cell address.
- If a sheet exists on only one side, it is reported as a missing sheet.

## Current Limitations

- Cell formatting such as fill color, font, border, and style is not compared yet.
- Inserted or deleted rows and columns are not auto-aligned; comparison is still address-based.
- `Git Prev` cannot be used for new files that do not have a committed version yet.

## Tech Stack

- .NET 8
- Windows
- WinForms
- NPOI
