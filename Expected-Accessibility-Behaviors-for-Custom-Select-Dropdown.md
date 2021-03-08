### Functionality Overview
Custom Select Dropdown is expected to behave as a menu dropdown. Each selection option would be a link to redirect user to read more about selected value

<small>**MVP disclaimer:** It's not an ideal accessible experience for the dropdown select to remain unchanged when the user has made a selection from the dropdown when no state has changed in the page. Without a change in ARIA, it's potentially conflicting when a user returns to the dropdown select and their selected option is not announced. A design change should be considered to support each selection option as a button that would trigger a dynamic update page's right side content with more details about selected value. </small>

### Mouse Behavioral Expectations
To expand dropdown select and show a series of selectable options:
* User hovers over dropdown select
* Dropdown select should remain expanded as mouse focus moves to series of options

To collapse dropdown select and hide a series of selectable options:
* User clicks to make a selection from series of options
* User clicks away from the series of selectable options

### Tap Behavioral Expectations 
_Touch devices register first tap as hover or mouse over events. A second quick tap triggers a click event.
This section almost mirrors the mouse behaviors with the exception of eliminating the hover functionality._

To expand dropdown select and show a series of selectable options:
* User taps dropdown select
* Dropdown should remain expanded as user taps desired option from series

To collapse dropdown select and hide a series of selectable options:
* User taps to make a selection from series of options
* User taps away from the series of selectable options
* User taps dropdown select again

### Keyboard/Focus Behavioral Expectations
* On focus of dropdown select should expand dropdown series of options with `Enter/Spacebar`
* Focus should shift to first option in dropdown series when dropdown is expanded
* `Tab/Shift+Tab` shifts focus to/away from dropdown select and its series of options
* `Up/down` arrows shifts focus between selectable options
* `Up/down` arrows should wrap series of options when user reaches top or bottom of list
* If dropdown select is expanded but focus is lost, the dropdown select should collapse.
* `Esc` should collapse the expanded dropdown select.

### Screen Reader (VoiceOver, VO) Behavioral Expectations
* On focus of dropdown select, VO should announce dropdown select with context for selection engagement
* On focus of dropdown options, VO should announce if option is current selection and provide current count in total number of options
* On selection of dropdown option, VO should announce dropdown select with updated context of user’s selection.
