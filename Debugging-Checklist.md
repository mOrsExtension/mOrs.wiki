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
 1. Under Color scheme test "Dark Grey" & "Light"
 1. From popup, select non-custom option and select `Set Custom Colors`
    * Select a few colors and save.
    * Confirm change of colors on popup & on section.
 1. Return to `Dark` (or whatever you want to use)

## Repealed Chapters
 1. In Omnibox type `ors 13; 657A`
 1. Confirm in both pages correct chapter number, chapter title, and "Note:"

## Complex chapter (ORS 90)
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
    * Confirm form div top `QUALIFIED THIRD PARTY VERIFICATION` & bottom `Date: _`:
    * I.e. No form ending mend line, form does not carry through (4)
    * Confirm form headings are formatted bold & heading color
    * Confirm text in parenthesis (`Signature of party...`) and underlines are normal/unformatted
    * Click `90.100` in form

### Table of Contents & Annotations
1. Scroll up to Table of Contents:
    * Begins: ~16pt `GENERAL PROVISIONS`
    * Followed by: ~12pt `90.100 Definitions`
    * Followed by: ~12pt Note   Consumer credit...
    * ...Later: ~16pt `MANUFACTURED DWELLING PARKS AND MARINAS`
    * Followed by: ~14pt not italic `(General Provisions)`
    * TOC ends: `90.875 Remedy for failure to give notice`
    * Followed by: closing one 2px box; "Whole ORS Chapter Annotations"; then opening new 2px box starting `GENERAL PROVISIONS`
 1. Click on "Whole ORS Chapter Annotations" dropdown
    * Check Court of Appeals link
    * Check Oregon Supreme Court link
    * Check Willamette Law link (WL)
    * Ctrl click on link at top; confirm navigation to ORS 90 Annos
 1. Click TOC link to 90.105; confirm internal navigation in page works.
 1. Scroll up a bit to "90.100 Annotations" dropdown; confirm 2 bullets (as of 2024)
 1. From menu or menu button `Collapse all`
 1. Scroll to TOC and use internal link to navigate to different ORS section
     * Confirm section automatically expands upon scroll

### Source Notes:
 1. Scroll up to bottom of 90.100
 1. Confirm links for 1999 onward
 1. In popup:
    * Switch lookup source to none; confirm notes disappear
    * Switch to Hein; confirm that all have Hein link
    * Switch to both; check pre and post 1999 link
    * Ctrl-click `1991 c.884`; confirm navigation to Hein page (after login)
    * Scroll to 90.160 source notes.
    * Ctrl-click source note for `2020 s.s.3 c.3`
    * Confirm navigation to 2020 3rd SS, c.3. (HB 4401)

### Floating menu button:
 1. Toggle full width/reading mode back & forth - confirm expected behavior
 1. Toggle collapse all and expand all - confirm expected behavior
 1. [TEMP DEPRECIATED Click `Previous Chapter`; after load `Next Chapter` 2x. Then `Previous Chapter` once more.] 

### MISC Checks
1. Future Amends
    * Scroll to ORS `90.303`
        * Confirm note div follows
        * Confirm div contains note and note section & both end before ORS 90.304
        * Confirm future amend section expands & collapses
        * Confirm date & border are highlighted (green/red = true/false) [doesn't work 7/3/25]
    * Ctrl-click on `chapter 39, Oregon Laws 2021`
        * Confirm link works

1. External links
   * Ctrl-Click on link to `105.105` (External link test)
        * Confirm navigation & auto scroll to section
        * Close tab
1. Subparagraph (L) issue
    * Scroll to `90.510`
    * Confirm proper indentation for `90.510 (1)(L)` (L is paragraph)
    * Scroll to `90.643`
    * Confirm proper indentation for `90.643 (3)(b)(L)` (L is subparagraph)
 1. End of Chapter
    * Scroll to end of chapter
    * Confirm ends with
        * [`Former ORS 90.940`]
        * Source note 
        * Close of both heading & nested subheading div boxes
    * Confirm heading & subheading both "stuck" to top of page

## TOC Additional Check
1. Omnibox `ors 458`
    * TOC ends with: `458.740 Project Facilitation`
    * Followed by: `Note: Definitions...` 
    * Followed by: burnt (renumbered) sections for 458.005 through 458.065
    * Followed by: new Heading box for `COMMUNITY-BASED HOUSING DEVELOPMENT`
    * Close tab

## Omnibox and Complicated Forms
 1. Omnibox `ors 105.124, 105.464`
    * Should load both in two separate windows
    * Both should be scrolled to correct pin cite.
    * Scroll down to confirm form
 1. Under popup menu > `Oregon Session Law Lookup Source` > `Ore. Legislature`
 1. Omnibox `ors 2024 c. 102`
    * Confirm that it takes you to HB 4063 (2024)
 1. Omnibox `ors 2020 ss2 c.1`
    * Confirm special session source note link works (SB 1701) (Won't directly work in Hein)
 1. Under popup menu > `Oregon Session Law Lookup Source` > `HeinOnline`
 1. Omnibox `ors 2023 c.549`
    * Confirm link works in Hein (HB 3443)
