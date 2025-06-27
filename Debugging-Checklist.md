# Test Checklist

## Bootup
 1. Uninstall existing version.
 1. Load Extension.
 1. Restart Browser.
 1. Inspect service worker (browse: `chrome://extensions/`; click `Details`; click `service worker`):
    * Seven files successfully loaded
    * userInitialData.json unpacked & user variables set

## Load simple chapter 
 1. In omnibox (F6) type `ors 96`; enter.
 1. Confirm navigation ('https://www.oregonlegislature.gov/bills_laws/ors/ors096.html#96')
 1. Confirm 'Volume 3, Title 10, Chapter 96: Line and Partition Fences' & '[2023 EDITION]' in heading
 1. Confirm 'open & highlighted volume (3), title (10) & chapter (96:Line and Partition Fences)'
 1. Confirm TOC exists
 1. Confirm no error messages in service worker

## Popup
 1. Locate popup in extensions (puzzle piece) menu & pin to toolbar.
 1. Confirm default settings:
    * Version (should match manifest & \README.md)
    * Display mode: Dark (popup should also be dark mode)
    * Session lookup source: Ore. Leg.
    * Checkboxes:
      * true (show repealed)
      * true (show source notes)
      * false (full width)
      * false (collapse by default)
      * true (show menu button)
      * false (show volume nav)
 1. Toggle each checkbox twice. For each:
      * Confirm operation changes and changes back on page
      * Confirm service worker shows "stored user data" & no errors
 1. Keep one changed.
 1. Close and reopen popup.
 1. Confirm that checkmark status stayed saved.
 1. Reload page (ORS 96).
 1. Confirm that changed checkmark status implemented.
 1. Confirm no errors on service worker

## Complex chapter 
1. In omnibox (search bar) enter `ors 90.675`
1. Confirm correct section is aligned at top of screen under `MANUFACTURED DWELLING ...` and `(Ownership Change)`
1. Confirm no errors on service worker
1. From TOC, click `90.425`
    * Confirm navigation as expected
    * Confirm Top Heading `LANDLORD REMEDIES`
1. Hover, collapse & expand via heading button (hover & click on leadline)
1. Check ORS 90.425 (10)(a)(B) & confirm nested indentation on paragraphs (a) through sub-sub-sub paragraph (a)(B)(i)(I) 
1. Check source note in text & ctrl-click source note for `2001 c.44`
    * Confirm navigation in new tab (`Chapter 44 Oregon Laws 2001 / HB 2031`)
    * Close tab
1. Scroll down to 90.453 (3) form
    * Confirm form div top & bottom:
    * I.e. No form ending mend line, form does not carry through (4)

## Table of Contents
1. Scroll up to Table of Contents:
    * (Begins) ~16pt `GENERAL PROVISIONS`
    * (followed by) ~12pt `90.100 Definitions`
    * (followed by) ~12pt Note   Consumer credit...
    * (later) ~16pt `MANUFACTURED DWELLING PARKS AND MARINAS`
    * (followed by:) ~14pt not italic `(General Provisions)`
    * (TOC ends with) `90.875 Remedy for failure to give notice`
    * (followed by) closing one 2px box; opening new 2px box starting `GENERAL PROVISIONS`
 1. Click TOC link to 90.105; confirm internal navigation in page works.

## Source Notes:
 1. Scroll up to bottom of 90.100
 1. Confirm links for 1999 onward
 1. In popup:
       * Switch lookup source to none; confirm notes disappear
       * Switch to Hein; confirm that all have Hein link
       * Switch to both; check pre and post 1999 link.

## Floating menu button:
 1. Toggle full width/reading mode back & forth - confirm expected behavior
 1. Toggle collapse all and expand all - confirm expected behavior
 1. Click `Previous Chapter`; after load `Next Chapter` 2x. Then `Previous Chapter` once more. 

####
####
1. (Detour) Navigate to ORS chapter 458
    * (TOC ends with)  `458.740 Project Facilitation`
    * (followed by) closed TOC box & burnt sections for 458.005 through 458.065
    * (followed by) new box for COMMUNITY-BASED HOUSING DEVELOPMENT
    * Close tab



        * Confirm form headings are formatted bold & heading color
        * Confirm text in parenthesis (`Signature of party...`) and underlines are normal/unformatted
        * Confirm form closes before sub (4) to (7)
        * Click `90.100` in form
1. Detour (navigate to `ors 105.124, 105.464` in omnibox)
    * Should load both in two separate windows
    * Both should be scrolled to correct pin cite.
    * Scroll down to confirm form in future amend section inside note
1. (Back in ORS 90)
    * Scroll to note following ORS 90.100 ***I`(Temporary provisions relating to COVID-19...)`***
    * Confirm 5 separate "Notes:" within temp provisions box
    * Confirm (Temp heading) sticks to top of box.
    * In first note section (Sec. 1.), click button
        * Confirm collapse & expansion.
    * Click `chapter 13, Oregon Laws 2020 (first special session)` link in button
        * Confirm navigation (`Oregon Laws 2020 First Special Session/Chapter 13/HB 4213`)
        * Close tab
    * Click source note for `2020 s.s.3 c.3`
        * Confirm navigation (`Oregon Laws 2020 Third Special Session/Chapter 3/HB 4401`)
        * Close tab
    * Scroll to ORS `90.394`
        * Confirm note div follows
        * Confirm div contains note and note section & both end before ORS 90.396
        * Confirm future amend section expands & collapses
        * Confirm date & border are highlighted (red = not true)
    * Ctrl-Click on link to `105.105`
        * Confirm navigation & auto scroll to section
        * Close tab
    * Scroll to `90.510` and confirm proper indentation for `90.510 (1)(L)` (L is paragraph)
    * Scroll to `90.643` and confirm proper indentation for `90.643 (3)(b)(L)` (L is subparagraph)
    * Scroll to end of chapter
    * Confirm ends with [`Former ORS 90.940`] followed by close of both heading & subheading div boxes
    * Confirm heading & subheading both "stuck" to top of page
1. In omnibox enter `ors 403.415`
    * Confirm navigation and auto scroll (requires chrome://flags or edge://flags "Smooth scrolling" on)
    * Confirm display of delayed repeal note within a section
    * Collapse and expand burnt section for ORS `403.415`
    * Scroll down to check ORS `403.435` as well (doesn't have period after section number, but should still work)
1. Go back to popup; type two ORS into Navigate box & enter two ORS (e.g. 197.96.040; 215.283"):
    * Turn source note off & on; confirm they disappear from page (and undisplayed page)
    * Turn burnt section off & back on & confirm that it works on page (and undisplayed page)
    * Turn on collapse all - confirm collapse on page (and undisplayed page)
    * Turn off menu - confirm menu gone (and undisplayed page)
    * Collapse all; expand and re-collapse a section manually with button on section
    * Navigate to different section from TOC; confirm automatically expands upon scroll
    * Under Session Law Lookup, select HeinOnline; confirm link works for:
        * Ordinary source note link (except 2021 not up as of 3/2/2022)
        * Special session source note link
        * Chapter xx, Oregon Laws YYYY link
    * Under Color scheme test "Custom", "Dark Grey" & "Light"
1. From popup, select non-custom option and select `Set Custom Colors`
    * Select a few colors and save.
    * Confirm change of colors on popup & on sections
1. Repeat steps above in Edge
1. Maybe someday, Firefox again?