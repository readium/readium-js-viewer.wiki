# Introduction

The Readium "web / cloud" reader and the Readium Chrome extension both support mixed _keyboard_ and _mouse_ interaction.

The HTML-based interface has been designed to accommodate the needs of users with disabilities, such as people with visual impairments. Readium has been tested with several screen readers (e.g. _ChromeVox_, _NVDA_, _Window Eyes_, _SuperNova_), but ; due to technological limitations in web browsers and screen readers ; the most suitable level of accessibility can effectively be achieved using **VoiceOver** on Mac OSX, and **JAWS** on Windows OS.

# Basic gestures

In order to navigate the application's user interface and to activate commands, the following basic keyboard actions can be used (with or without a screen reader):

* "**tab**" and "**shift+tab**" moves the keyboard focus across the main controls (buttons, links, sliders, etc.). Note that the focused item gets highlighted using a dotted border + glowing surround.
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
* Audio Media Overlays - increase volume: '**w**'
* Audio Media Overlays - decrease volume: '**q**'
* Audio Media Overlays - mute / unmute: '**a**'

# Customisation

The "settings dialog" contains a section to configure keyboard shortcuts. Each command has a dedicated text input field, where the keyboard shortcut can be typed-in (e.g. "shift + control + alt + o"). Note that upper and lower case characters are treated equally, and space separators are optional. The '+' signs are a mandatory part of the syntax, to separate keyboard modifiers and the key character. Also note that the last character becomes of the HTML access key (e.g. "shift + control + alt + o" => access key is 'o'). Next to the text input field, there is a button to restore the default keyboard shortcut. There are also buttons above and below the list to reset the entire set of keyboard shortcuts.

For the new configuration to take effect, the browser page must be reloaded (a popup message reminder is displayed when keyboard shortcuts are changed).

Note that no checks are performed to avoid duplicated shortcuts or invalid key combinations. This feature may be introduced in a future version of Readium web reader.

# Reading the book content

To reach the frame containing the actual e-book pages, screen reader users can navigate via the TOC sidebar (table of contents): each time a heading link is activated, the keyboard focus is automatically redirected to the content frame. Once there, screen readers should be able to read the document presented within the frame.

# Known caveats

Some web browsers disable keyboard interactivity when entering fullscreen mode. Also note that web browsers usually implement security measures that require user confirmation before fullscreen activation, thus making the single-key shortcut fail on some platforms (in which case, tab-navigating to the fullscreen button is the recommended alternative method to activate the command).

JAWS (unlike other screen readers tested) sometimes gets out of sync with the item that is currently keyboard-focused, particularly when navigating the user interface using fast successions of keyboard commands. Usually, a "tab" + "shift tab" sequence re-syncs JAWS's internal buffer, and the next "enter" or "space" keystroke is then able to activate the correct button. Sometimes also, JAWS repeats the same user interface label despite the keyboard focus moving correctly, like if JAWS's internal buffer was "stuck". When that happens, "alt tab" can be used to switch the application window, or alternatively "ctrl r" / "F5" can be used to reload the page (which usually seems to "cure" JAWS's erroneous state).