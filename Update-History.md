# Updates

## Version 0.9.3
 * Fixes TOC on chapters with abbreviated titles
 * Fixes navigation from search bar for session law (e.g. `ors 2023 c.123`)

## Version 0.9.2
 * Bug fixes & cleanup
 * Added page mutation observation so page navigation works consistently

## Version 0.9.1
 * Added annotations to bottom of ORS

## Version 0.9.0

 * Migrated to new gitHub page

## Version 0.8.7

* built import/export via text for color palettes
* allowed loading default color palettes in to customize
* redid options.js

## Version 0.8.6

* Built navigation div for volumes/titles/chapters
* Opens & highlights current chapter
* Menu allows navigation to next/prev chap from button
* Fixed variety of form-based issues
* Updated hiding to act and not create issues with phantom margins.
* Fixed scroll issues so chapter is at top on clicking

## Version 0.8.5

* Created (Temporary Provisions) divs
* Updated options page for user-defined color scheme
* Updated search help file
* Cleaned up some .css issues
* Improved popup functionality & communication with tabs
* Made all sections collapsible (including temp/further amended)
* Fixed omnibox issues
* Broke forms!?

## Version 0.8.4

* Toggling source notes & toggling full width fully implemented
* Allows switching of session law reader without reloading
* Made improvements to popup -> tab communications
* Fixed newly created bugs with runtime.sendMessage and .addListener

## Version 0.8.3

* Collapsing buttons work
* Full width/reading mode toggle works
* Significant cleanup of promises and other code

## Version 0.8.2

* Roman numerals work
* Note & form divs work
* Starting work on button functionality

## Version 0.8.1

* Making progress; not quite up to 0.7.18 standards.
* Heading & TOC work
* Subunit recognition mostly works; except roman numerals (subsubparagraphs)
* Heading & section divs work (not notes or forms yet)
* Code is definitely looking cleaner

## Version 0.8.0

* Dusted off project and starting making changes to make it more DOM friendly.
* Broke most of it.

## Version 0.7.18

* Fixed burnt sections at beginning of chapter interfering with TOC
* Made headings sticky to page
* Redid collapsing/expanding of sections and links
* Adding collapse feature to burnt sections
* Updated error logging
* Updated css styles throughout

## Version 0.7.17

* Various debugging & starting to create an error checking list for possible publication

## Version 0.7.16

* Updated Omnibox to work with special sessions
* Created mORSerror.md as redirect for errant searches

## Version 0.7.15

* Links to 2020 (and 2021) special sessions fixed (not yet on omniBox)
* Bugfixes for forms

## Version 0.7.14

* Issues fixed with options.js & custom colors (for Chrome, not Firefox)

## Version 0.7.13

* Finished ORS 2021 tweaks
* Redid replacement text functionality
* Fixed bug with neighboring note sections

## Version 0.7.12

* Began tweaks on 2021 ORS Edition
* Finished service worker handling of info/warning logs
* Fixed bug with leadlines ending in quotation marks

## Version 0.7.11

* Coordinated differences between firefox & chrome versions to maximize overlap
* Updated error & info logging
* Debugged various issues

## Version 0.7.10

* Merged back Firefox branch so extension can work on Firefox or Chrome

## Version 0.7.9

* Custom css options page functional and stable, if not entirely complete

## Version 0.7.8

* Moved data into separate files
* Built data reader
* Custom css progress
  * Example ORS chapter drafted
  * Manipulating stylesheets not back to fully stable yet.

## Version 0.7.7

* Reorganized content scripts
* removed css from background & css file injection to fix persistance issue
* fixed roman numeral bug

## Version 0.7.6

* Bugfix - buttons are working again
* use of css sheets reorganized to clean code

## Version 0.7.5

* Height of collapsed sections automatically resizes

## Version 0.7.4

* Page menu can be removed from options popup

## Versions 0.7.1 - 0.7.3 (cumulative update)

* Bugfixes & tweaks

## Version 0.7.0

* Omnibox works with 'mors'
* Created simple data validation for form
* Redid version numbering

## Version 0.6

* Updates to menu defaults:
  * hiding repealed sections
  * hide source notes
  * set default collapse all

## Version 0.5

* Added toggle button to show/hide source notes & repealed/renumbered sections

## Version 0.4

* Migrated to updated Chrome Manifest version 3

## Version 0.3

* Hosted to GitHub
* Separates table of contents; sections; forms and notes into separately styled divisions
* Collapsible sections
* Links to internal and external ORS sections
* Links to source notes / session laws in Oregon Laws at HeinOnline (for state employees) or from Oregon legislature.
* Identifies & tabs different subdivision units for subsections, paragraphs, subparagraphs, etc.
* Links to preface
* Dark and light modes
