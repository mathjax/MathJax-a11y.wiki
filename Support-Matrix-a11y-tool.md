For background on the larger project, see https://github.com/mathjax/MathJax/wiki/Semantic-Enrichment-project.

## Demo 

A demo is available at https://mathjax.github.io/MathJax-RespEq/Semantics-Lab/walker/. 

## Videos

We have been creating short videos to demonstrate how the accessibility tool works on various combinations of browsers, operating system, and screenreaders. 

The videos can be found at https://www.youtube.com/playlist?list=PL1ATLkPgTEBoIBkY6Ee9rdgAJaJtISOE8.

## Using the accessibility tool

The a11y tool is used as follows

* an equation needs to be in the focus, e.g., by tabbing to it (MathJax puts its output in the tab order starting with v2.6)
* start: press <kbd>shift+space</kbd> to start the tool; this should result in the equation being highlighted and AT voicing the full speech string.
* exploration: use the arrow keys. <kbd>Up/down</kbd> to change subexpression level, <kbd>left/right</kbd> to navigate an individual level.
* stop: press <kbd>esc</kbd> to stop the a11y tool.

Special screenreader modes

* Since the a11y tool has to provide its own navigation, you might have to leave the navigation mode provided by the screenreader, e.g.,
  * NVDA: Browse/Focus Mode is switched via NVDAkey+space (default: INS). If MathJax's SVG output is used, NVDA might switch to Focus Mode automatically (in particular on older Windows Versions).
  * Window Eyes Browse Mode is switched via ctrl+shift+a
  * JAWS Virtual PC Cursor is switched via JAWS+z (default: INS)
  * VoiceOver: no mode but shift+ctrl+cmd+KEY will trigger direct input
  * ChromeVox: no extra switching necessary
  * Orca: ORCA+A (default: INS)

### Results.

The table below summarizes the results from testing and user reports.

Some notes on current bugs:

* IE
  * currently, the a11y tool  does not support IE<10.
* Mobile
  * we do not yet support mobile browsers / touchscreen interfaces but have plans for it.
* Browser have trouble announcing role=math. This makes it hard for users to detect if there's even a chance the a11y tool is present. 
  * We will implement an indicator to inform the user that the tool is present.
* We are planning to implement an indicator to indicate when hitting an "edge" (the "horizontal" end of a level)
* Usability summary: +1 minor bugs, 0 significant bugs, -1 not usable.

| Screenreader  | Browser |   OS  | Usable? | Bugs |
| ------------- | ------- | ----- | ------- | ---- |
| ChromeVox    | Chrome | any | +1 |if navigating too quickly, ChromeVox might read "d i v" instead of the live region's text (the region is on a `<div>`). |
| NVDA | Firefox | WinXP | 0 |initial full speech string is not voiced |
| NVDA | Firefox | Win7 | 0 |initial full speech string is not voiced |
| NVDA | Firefox | Win8.1 | 0 |initial full speech string is not voiced |
| NVDA | Firefox | Win10 | 0 |initial full speech string is not voiced |
| NVDA | Chrome | WinXP | 0 |initial speech string is not voiced; sometimes first node of a layer is  not voiced|
| NVDA | Chrome | Win7 | 0 |initial speech string is not voiced; sometimes first node of a layer is  not voiced|
| NVDA | Chrome | Win8.1 | 0 | initial speech string is not voiced; sometimes first node of a layer is  not voiced|
| NVDA | Chrome | Win10 | 0 | initial speech string is not voiced; sometimes first node of a layer is  not voiced|
| NVDA | MS Edge | Win10 | DNA | [Edge issues prevent MathML support by NVDA] |
| NVDA | IE11 | Win10 | 0 | initial speech string is not voiced |
| NVDA | IE11 | Win8.1 | 0 | initial speech string is not voiced |
| NVDA | IE10 | Win7 | 0 | initial speech string is not voiced |
| VoiceOver | Safari | OSX | +1 | Fences highlighting bug, https://github.com/zorkow/speech-rule-engine/issues/29 |
| VoiceOver | Chrome | OSX | +1 | no bugs |
| VoiceOver | Firefox | OSX | DNA | [FF not exposing live regions yet](https://www.marcozehe.de/2015/08/25/improvements-in-accessibility-for-mac-os-x-in-firefox-41/) |
| Window Eyes | Firefox | Win10 | +1  |voices dashes (plus-or-minus) |
| Window Eyes | Chrome | Win10 | +1 | no bugs  |
| Window Eyes | MS Edge | Win10 | +1 | no bugs |
| Window Eyes | IE 11 | Win10 | +1 | no bugs |
| Window Eyes | Firefox | Win8.1 | +1 | voices dashes (plus-or-minus) |
| Window Eyes | Chrome | Win8.1 | +1 | no bugs |
| Window Eyes | IE 11 | Win8.1 | +1 | voices dashes (plus-or-minus) |
| Window Eyes | Firefox | Win7 | +1 | no voicing |
| Window Eyes | Chrome | Win7 | +1 | a system sound ("pling") overlaps with Window Eyes's voicing on each arrow key |
| Window Eyes | IE 10 | Win7 | +1 | no bugs |
| Window Eyes 9.1 | Firefox | WinXP | +1 | voices dashes (plus-or-minus) |
| Window Eyes 9.1 | Chrome | WinXP | ?? | https cert issue with SRE | 
| JAWS | Firefox |  WinXP | +1 | artifacts precede speech output (page title on first element in level, otherwise "blank"); reads raw MathML from AsssitiveMML when focusing on expression; voices dashes (plus-or-minus)|
| JAWS | Firefox |  Win7 | +1 | artifacts precede speech output (page title on first element in level, otherwise "blank") -- this can disappear after a while; reads raw MathML from AsssitiveMML when focusing on expression; voices dashes (plus-or-minus)|
| JAWS | Firefox |  Win10 | +1 | artifacts precede speech output (page title on first element in level, otherwise "blank")  -- this can disappear after a while; reads raw MathML from AsssitiveMML when focusing on expression; voices dashes (plus-or-minus)|
| JAWS | Chrome |  WinXP | +1 | artifacts precede speech output (see above); reads raw MathML from AsssitiveMML when focusing on expression; voices dashes (plus-or-minus)|
| JAWS | Chrome |  Win7 | +1 | artifacts precede speech output (see above)  -- this can disappear after a while; reads raw MathML from AsssitiveMML when focusing on expression; voices dashes (plus-or-minus)|
| JAWS | Chrome |  Win10 | +1 | voices dashes (plus-or-minus)|
| JAWS | MS Edge |  Win10 | DNA | [Edge issues prevent MathML support by JAWS]|
| JAWS | IE11 |  Win8.1 | +1 | artefacts precede speech output (see above); reads raw MathML from AsssitiveMML when focusing on expression|
| JAWS | IE11 |  Win10 | +1 | artefacts precede speech output (see above); reads raw MathML from AsssitiveMML when focusing on expression|
| JAWS | IE10 |  Win7 | -1 | no voicing; reads "blank" on each exploration |
| JAWS | FF |  Win8.1 | +1 | reads raw MathML from AsssitiveMML when focusing on expression|
| JAWS | Chrome |  Win8.1 | +1 | "blank" precedes speech output; reads raw MathML from AsssitiveMML when focusing on expression|
| JAWS 13 | Chrome |  Win7 | +1 | voices dashes (plus-or-minus) |
| JAWS 13 | Firefox |  Win7 | +1 | voices dashes (plus-or-minus) |
| Orca | Firefox | Ubuntu 15.10 | 0 | initial full speech string is not voiced |
| Orca | Web | Ubuntu 15.10 | DNA | [WebKitGTK not fully accessible] |
| Orca | Chrome(ium) | Ubuntu 15.10 | DNA | [Chrome not accessible] |
| Dolphin Screenreader | IE11 | Win10 | -1 | [does not seem to support live regions] |
 

### Other plans

* Build vagrant files to provision modern.ie VMs with screenreaders
  * modernie now has vagrant-ready VMs
  * provisioning via powershell scripts is possible but needs to be figured out
  * nvda, jaws, window eyees have silent install options.
  * chocolatey (mentioned in provisioning windows vagrant boxes) has nvda and jaws packages
  