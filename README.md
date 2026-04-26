# Offline Text Compare

A fully offline, self-contained HTML page for comparing two texts and visualizing differences line by line.

## Overview

This project provides a local text comparison tool built in plain HTML, CSS, and JavaScript.
It runs directly in the browser from a local file and does not require any server.

## Key Features

- Compare two text inputs side by side.
- Line-level diff output with:
  - `=` unchanged lines
  - `+` inserted lines
  - `-` deleted lines
  - `~` changed line pairs
- Inline highlighting for modified words inside changed lines.
- Summary counters for unchanged, inserted, deleted, and changed rows.
- Utility actions:
  - Swap texts
  - Clear both inputs
  - Convert to lowercase
  - Sort lines
  - Replace line breaks with spaces
  - Trim excess whitespace
- Keyboard shortcuts:
  - `Ctrl + Alt + C` compare
  - `Ctrl + Alt + R` clear
  - `Ctrl + Alt + S` swap

## Privacy and Offline Behavior

- No external scripts, APIs, CDNs, analytics, ads, or social widgets.
- No cookies, consent banners, or browser storage usage.
- No network requests are made by this tool.

## How to Use

1. Open `compare_text.html` in any modern browser.
2. Paste the first text in the left box and the second text in the right box.
3. Click **Compare**.
4. Review the diff table and summary chips.

## JSON-Friendly Line Matching

The line matcher normalizes trailing whitespace and trailing commas when aligning lines.

Example:

Left:

```json
{
 "jsonname": "jsonvalue"
}
```

Right:

```json
{
 "jsonname": "jsonvalue",
 "jsonname1": "jsonvalue1"
}
```

In this case, the second line is treated as equivalent, and only the new third line is shown as inserted.

## Technical Notes

- Line diff is implemented with an LCS (Longest Common Subsequence) algorithm.
- Adjacent delete+insert operations are merged into a single changed row for readability.
- Word-level inline changes inside changed rows also use LCS.

## Browser Compatibility

Works in current versions of Chrome, Edge, Firefox, and Safari.

## File Structure

- `compare_text.html`: Complete app (HTML, CSS, and JavaScript in one file)
- `README.md`: Project documentation
