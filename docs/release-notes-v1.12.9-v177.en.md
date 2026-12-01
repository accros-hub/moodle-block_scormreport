# Course Report 1.12.9-v177 — Release notes

This release includes the MMRT-293 maintenance and compatibility work accumulated since v1.12.8-v174:

- Preserves notification history in course backups and restores each notification using Moodle's user mapping.
- Improves report scalability by streaming historical activity logs and bounding tutor login lookups.
- Adds accessible free-text search for visible report rows. Search is case- and accent-insensitive, treats special characters literally, and combines with the existing filters.
- Uses the effective Moodle language for sorting and displayed dates, and fixes JavaScript initialization in filtered detail views.
- Renders the compliance dashboard and reminder form with Moodle Mustache templates, moves reminder interactions into the AMD module, and uses Moodle autoloading for the license class.
- Applies Frankenstyle naming to plugin helper functions, adds the required GPL header to the PDF pagination helper, and improves the trial-request confirmation message.
- Replaces deprecated Bootstrap badge variants with supported background utilities, preserving report status colors and contrast, including in Moodle 5.3.
- Preserves the commercial licensing model: the free-trial term is 30 days from license issuance. Declared compatibility remains Moodle 5.0–5.3.
