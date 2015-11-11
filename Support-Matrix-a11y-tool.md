This table summarizes the results from testing and user reports.

The focus lies of this page on the interaction with screenreaders since the a11y tool works well on its own.

* The a11y tool is used as follows
  * an equation needs to be in the focus, e.g., by tabbing to it (MathJax puts its output in the tab order starting with v2.6)
  * start: press <kbd>shift+space</kbd> to start the tool; this should result in the equation being highlighted and AT voicing the full speech string.
  * exploration: use the arrow keys. <kbd>Up/down</kbd> to change subexpression level, <kbd>left/right</kbd> to navigate an individual level.
  * stop: press <kbd>esc</kbd> to stop the a11y tool.
* Special screenreader modes
  * Since the a11y tool has to provide its own navigation, users have to leave special modes provided by the screenreader, e.g.,
    * NVDA: Browse/Focus Mode is switched via NVDAkey+space 
    * Window Eyes Browse Mode is switched via ctrl+shift+a
    * JAWS Virtual PC Cursor is switched via INS+z
    * VoiceOver: no mode but shift+ctrl+cmd+KEY will trigger direct input
    * ChromeVox: no extra switching necessary

### Results.

* IE
  * the a11y tool does not yet support IE due to lack of xpath support in IE; the speech is garbled but we record the interaction anyway.
* Mobile
  * we do not yet support mobile browsers / touchscreen interfaces.


| Screenreader  |     Browser |   OS  | Bugs  |
| ------------- | ----------- | ------| ------|
| ChromeVox    | Chrome | any | if navigating too quickly, ChromeVox might read "d i v" instead of the live region text. |
| VoiceOver | Safari | OSX | serious highlighting issues, partially hiding the equation even after leaving; this applies to other WebKit browsers as well |
| VoiceOver | Chrome | OSX | no bugs |
| VoiceOver | Firefox | OSX | no voicing |
| JAWS | Firefox |  WinXP--Win10 | artefacts precede speech output (page title :-( or jsut "blank")|
| JAWS | Chrome |  WinXP--Win10 | artefacts precede speech output (page title :-( or jsut "blank")|
| JAWS | Microsoft Edge |  Win10 | no voicing|
| NVDA | Firefox | WinXP--Win10 | initial speech string is not voiced |
| NVDA | Chrome | WinXP--Win10 | initial speech string is not voiced, sometimes first node of a layer is  not voiced|
| NVDA | MS EDGE | Win10 | no voicing |
