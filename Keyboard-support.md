# Introduction

The Readium "web / cloud" reader and the Readium Chrome extension both support mixed _keyboard_ and _mouse_ interaction.

The HTML-based interface has been designed to accommodate the needs of users with disabilities, such as people with visual impairments. Readium has been tested with several screen readers (e.g. _ChromeVox_, _NVDA_, _Window Eyes_, _SuperNova_), but ; due to technological limitations in web browsers and screen readers ; the most suitable level of accessibility can effectively be achieved using **VoiceOver** on Mac OSX, and **JAWS** on Windows OS.

# Basic gestures

In order to navigate the application's user interface and to activate commands, the following basic keyboard actions can be used (with or without a screen reader):

* "_**tab**" and "**shift+tab**" moves the keyboard focus across the main controls (buttons, links, sliders, etc.). Note that the focused item gets highlighted using a dotted border + glowing surround.
* "**enter**" or "**space**" keystrokes activate buttons and associated commands.
* "**left**" and "**right**" arrow keys change slider values, and select radio button options.
* the "**escape**" key closes popup dialogs.
* pre-defined **single-key shortcuts** are directly associated with specific commands (see list below).
* HTML "**access keys**" identical to the single-key shortcuts are also exposed. This redundant access mechanism is necessary, because some screen readers disable Readium's standard keyboard gestures. Depending on web browsers, operating systems, and whether or not a screen reader is running, accesskeys can be triggered using a combination of "**ctrl**" and "**alt**" modifiers. On some system configurations, querying an access key results in the keyboard focus moving to the corresponding button, which then requires an extra keystroke for activation ("enter" or "space" key).

# Command shortcuts

* Goto to previous page: '**left arrow**' or '**1**'
* Goto to next page: '**right arrow**' or '**2**'
* Show / hide the TOC sidebar (table of contents): '**t**'
* Switch to library view: '**b**'
* Toggle "night theme" mode: '**n**'
* Hide the toolbar: '**x**'
* Show the toolbar: '**v**'
* Enter / leave fullscreen mode: '**h**'
* Open settings dialog: '**o**'
* Close settings dialog (save and apply options): '**s**'
* Close settings dialog (ignore options changes): '**c**'
* Audio Media Overlays - play / pause: '**p**' or '**m**'
* Audio Media Overlays - previous phrase: '**y**'
* Audio Media Overlays - next phrase: '**u**'
* Audio Media Overlays - show / hide advanced control panel: '**g**'
* Audio Media Overlays - escape current context: '**r**'
* Audio Media Overlays - increase speech rate: '**l**'
* Audio Media Overlays - decrease speech rate: '**j**'
* Audio Media Overlays - reset speech rate: '**k**'
* Audio Media Overlays - increase audio volume: '**w**'
* Audio Media Overlays - decrease audio volume: '**q**'
* Audio Media Overlays - reset audio volume: '**a**'

# Known caveats

Note that some web browsers disable keyboard interactivity when entering fullscreen mode. Also note that web browsers usually implement security measures that require user confirmation before fullscreen activation, thus making the single-key shortcut fail on some platforms (in which case, tab-navigating to the fullscreen button is the recommended alternative method to activate the command).
