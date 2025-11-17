OJS CSS Toolkit

A small, modular CSS toolkit for Open Journal Systems (OJS).

This project provides simple, drop-in stylesheets to fix common usability and accessibility issues found in default OJS themes, such as poor printing layouts, distracting reading interfaces, and basic accessibility failures.

Key Features

Bad Accessibility: Default OJS themes often fail basic accessibility (a11y) checks, like invisible keyboard focus or low-contrast links.

Awful Print Layouts: Trying to print an article usually gives you the header, footer, sidebar, and half the internet. A waste of paper.

Distracting Reading: Sidebars and nav menus everywhere when you're just trying to read a paper.

This toolkit provides a separate file for each fix.

What's Inside

You can use one, two, or all three stylesheets. They are independent and do not conflict.

1. utility-accessibility-fix.css

What it does: Fixes two of the most common web accessibility failures.

Why:

High-Contrast Links: Forces all links to be a high-contrast blue and underlined for clear visibility.

Visible Focus Rings: Adds a bright blue "glow" around interactive elements for users navigating with a keyboard.

2. utility-print-optimizer.css

What it does: Uses @media print to re-format the page when a user presses Ctrl+P.

Why:

Saves paper by hiding non-essential elements like the header, footer, and sidebar.

Formats the article title, author, and text into a clean, document-style layout.

3. utility-focus-reader.css

What it does: Auto-detects the article page (.page_article) and applies a cleaner layout.

Why:

It hides the sidebar to minimize distractions.

It centers the article in a single column and increases the font size slightly for better readability.

How to Use

No coding is required. The files can be uploaded directly in the OJS admin panel.

Download the .css file you want to use.

Log in to OJS as a Journal Manager.

Navigate to Settings > Website > Appearance tab.

Scroll down to the Journal Stylesheet section.

Upload the file and click Save.

The changes will be applied immediately.

Combining Files: If you wish to use all three utilities, you can copy the contents from each file and paste them into a single .css file. Upload that combined file.

License

MIT License.