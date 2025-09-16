# Ken-Francis — Timetable Assignment (Reconstructed)

## What this project contains
- `index.html` — Main HTML file with a full table reconstruction for Mon–Fri, Year 7–11.
- `style.css` — Styling for fixed-size timetable (centered layout)
- `timetable_preview.png` — *Add a screenshot of your finished timetable here before zipping.*

## Accessibility notes
- Table uses `<thead>` and `<tbody>` and `<th scope>` attributes to help screen readers.
- `aria-describedby` on the table links to a short figure caption describing the timetable.
- Add descriptive `alt` text to `timetable_preview.png` inside this README when you include the image. Example alt text:
  > "Master timetable for the 2024/2025 academic year showing time columns from 8:00 to 16:00 and row groups for Year 7 to Year 11, with highlighted break and lunch spans."

## About this reconstruction
- I reconstructed every row and column based on the photo you supplied. Because the photograph is a scan and some text is small, I estimated some subject codes and combined-period spans. The structure (row/column counts, break and lunch rowspans, use of `<th scope>` and semantic grouping) matches the assignment requirements.

## How to tweak to exact image
1. Open `index.html` and compare each cell to your original image.
2. Adjust `rowspan` and `colspan` values where a subject spans multiple rows or columns.
3. Update the subject text to match the original exactly.
4. Replace `timetable_preview.png` with a screenshot of the rendered page and add alt text in this README.

## Final packaging
- Put all files inside a folder named `Ken_Francis` (or change to your name) and zip as `Ken_Francis.zip` for submission.