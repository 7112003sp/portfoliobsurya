# Surya’s portfolio

Extract the ZIP and open index.html in a browser. Edit the files in VS Code, save and refresh. To publish, upload index.html, style.css and resume.html together. Keep this guide for yourself.

## How to explain it in an interview

“I used ChatGPT to help build a static portfolio with HTML and CSS. The navigation links jump to sections on the page. I used Flexbox for rows of links and CSS Grid for the project cards. A media query switches the projects to one column on smaller screens.”

## Try these changes before the interview

1. Open index.html and find href="#projects". The browser looks for id="projects". Change both to work, keeping the # in the link only. Update the View projects link too. Test both links.
2. Find the QuickShow article. Copy the entire article inside the more div and change the title. The new card flows into another row. Undo the change after testing.
3. In style.css, change the three 1fr values on .more to two 1fr values. Each 1fr gets one equal share of the free space. Resize the window below 850 pixels to see the one-column rule take over.
4. Find article .links and disable margin-top: auto. Compare the link positions in cards with different amounts of text. The automatic margin uses spare vertical space to keep links at the bottom.
5. Open resume.html. Use Ctrl+P or Command+P. The @media print rule hides the navigation in print preview.

The email link opens a mail app. There is no backend, form submission, JavaScript or animation in this portfolio. The project demos run on their own websites. The project list in resume.html is separate, so update both HTML files when adding work.
