# What I fixed 

- Created a Loadouts page with four profiles.
- Added a Match Summary and improved the feedback form.
- Added a favicon and navigation links across all pages.
- Corrected the Game Mode Groups table and added Match 5.
- Added mobile-friendly table scrolling.
- Added active navigation links and keyboard focus styling.
- Added map tips and improved the loadout descriptions.
- Checked the navigation links and active page links.
- Improved the results table colours.
- Added comments to explain important HTML and CSS sections.
- Created a Player Guide page with tips, bookmarks and a playstyle comparison table.

# What I tested

1. Results page: Checked that all five matches appear correctly. Status: PASS.
2. Navigation: Checked that the active link changes on all five pages. Status: PASS.
3. Feedback form: Tested a rating of 11. Status: PASS, browser blocked submission.
4. Maps page: Checked that all three map images display. Status: PASS.
5. Loadouts page: Checked that all four profiles and the comparison table appear. Status: PASS.
6. Responsive layout: Checked desktop and a narrow browser window. Status: PASS
7. Player Guide bookmarks: Tested all four section links. Status: PASS.
8. Player Guide table: Checked all four playstyles and three columns. Status: PASS.
9. Feedback form: Empty fields and invalid ratings were blocked, while valid details were accepted. Status: PASS.
10. Game Mode Groups: Checked WIN and LOSS colours. Status: PASS.
11. Navigation: Checked all five pages and active links. Status: PASS.
12. Mobile layout: Checked all five pages at 400px width. Status: PASS.

# What I learned

- `rowspan` makes one table cell cover multiple rows.
- `colspan` makes one table cell cover multiple columns.
- An active link highlights the navigation link for the page I'm currently viewing.
- A relative image path tells the browser where an image is stored in relation to the HTML file.
- CSS controls the appearance and layout of my website.
- HTML comments explain the purpose of different sections of code.

# One mistake I can now fix by myself

- I can now fix incorrect HTML table structures by checking that opening and closing tags are in the correct order.
- I can also find CSS rules in the wrong section and move them where they belong.

# Image Credits

- Shipment map image: https://www.gamesatlas.com/images/call-of-duty/mobile/Shipment-Call-of-Duty-Mobile-Map.jpg
- Terminal map image: https://i.blogs.es/d94056/terminal/840_560.jpeg
- Rust map image: https://www.ggrecon.com/media/xanpxccx/rust-1.jpg

 # HTML Concepts I Found

- Block element: `p` in MW4 Fan Zone.html — displays paragraphs on separate lines.
- Inline element: `a` in maps.html — creates links within the page.
- Div: `div` in loadouts.html — groups content into containers.
- Span: Not found in the original examples.
- ID: `shipment` in maps.html — identifies the Shipment map section.
- Class: `loadout-card` in loadouts.html — applies styling to loadout cards.
- The two divs appeared on separate lines because div is a block element.
- The two spans stayed together within the paragraph because span is an inline element.

# Final HTML Questions

1. Two block elements: `div` and `p`.
2. Two inline elements: `span` and `a`.
3. A div groups elements together into a block container.
4. A span targets or styles a small piece of inline content.
5. An ID identifies one unique element, while a class can be reused on multiple elements.
6. I use `#match-summary` to jump to the Match Summary section, while `.summary-box` styles the summary container.