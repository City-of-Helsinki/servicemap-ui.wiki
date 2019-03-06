# General
Accessibility requirements are based on European directive [EN 301 549 ](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/01.01.02_60/en_301549v010102p.pdf), which uses [WCAG 2.1](https://www.w3.org/TR/WCAG21/) (Web Content Accessibility Guidelines) as basis for web accessibility.

## Useful links
[https://vm.fi/saavutettavuusdirektiivi](https://vm.fi/saavutettavuusdirektiivi)

[https://webaim.org/techniques/keyboard/](https://webaim.org/techniques/keyboard/)

[https://www.w3.org/TR/WCAG20-TECHS/](https://www.w3.org/TR/WCAG20-TECHS/)

[https://www.powermapper.com/tests/screen-readers/aria/](https://www.powermapper.com/tests/screen-readers/aria/)

## Screen readers
* Screen reader focus has been on NVDA

## Elements
### Headings
* Use Headings (h1,h2) to structure your site in meaningful way. Screen readers have a way to move from heading to heading or next heading2 etc. So headings should be used in a way that allows screen reader users to move in a meaningful way.
* *DO NOT* use h1,h2... for styling purposes. Headings are meant to be used for structural purposes as landmarks etc.
### Buttons
* Use button elements or roles when the click doesn't take user to a new page or position in page.
* If button opens content, like a collapsible element, it should not change focus and should have a aria-pressed attribute which is toggled on click. This way screen reader tells user that button is pressed or not pressed. Giving control to user to proceed on their own pace.
* Avoid using disorienting autofocus if possible.
* If using another element as a button use role="button" attribute
### Modals/dialogs
* Use role="dialog" on modal elements.
* Make sure user can't leave modal element with tab or arrow keys.
* Have close button that closes the modal and returns user to previous position
### Links
* Links are elements that take the user to either new page or completely different part of the current page.
* If element is not a link element it should have a role="link" to pass the information to screen readers
* Link should describe what it does. (example "from here" -> "Buy tickets from here")
* Avoid multiple subsequent links to same page
### Icons
* If element contains only icon it should have a aria-label to describe the action
### Images
* Image should contain descriptive alt text or be hidden from screen readers
### Search results
* Links with heading text which is read first for fast browsing capabilities
* Small description text for further information if required

## Useful tricks
* Using transparent outline on focus elements shows focus indicator on windows high contrast mode without changing visually anything in normal page