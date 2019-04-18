# Container
Basic content wrapper with margin and padding from theme spacing units.
## Props
* paper - boolean - default `false`  - Set true if wrapper component should use MUIPaper component 
* title - string - default `null` - Title text for content if required
* titleComponent - string - default `h3` - Prop for title MUITypography component should use  one of the following (`h1`,`h2`,`h3`,`h4`,`h5`,`h6`)

# SearchBar
## Props
* backButtonTarget - string - default null - If set changes back button to take people to target location rather than back in history.
* hideBackButton - boolean - default `false` - Option to remove back button
* onSubmit - function(event, inputValue) - `required` - Callback function that is run on search submit with current input value as second argument
* placeholder - string - `required` - Text for input placeholder

# TitleBar
## Props
* title - string - `required` - Text for title bar
* titleComponent - string - default `h3` - Prop for title MUITypography component should use  one of the following (`h1`,`h2`,`h3`,`h4`,`h5`,`h6`)

# Lists
## ResultList
Result list is a list container that uses MUIList and renders search results. Result list has a title text and result count as header. Title text and result is read as a single line with screen reader.
### Props
* data - array<object> - Array of data objects for rendering list items
* listId - string - Unique id name for keeping list item id's unique for each list. Used for aria-labelledby
* onItemClick - function(event, data) - Function which is run on list item click and receives event and data object for current item.
* title - string - Title text that is shown with result count
### Used component
* **ResultItem**

# List items
## ResultItem
ResultItem is a component that renders unit data to ResultList. ResultItem takes unit object as parameter and presents title, distance, type, and accessibility information to user. 
### Accessibility
For screen readers this item is read as a link(`<a>`-element). All elements within ResultItem are read by screen reader within the title heading element. Screen reader is meant to ignore divider elements from list count.
### Props
* bottomRightText - string - Text for bottom right corner of list item
* icon - component - Icon component for rendering icon
* onClick - function - OnClick event for list item
* subtitle - string - Text for subtitle element under title
* title - string - Text for title element

## SimpleListItem
Basic list item used to create simple single line text or link element.
### Props
* button - bool - If element is supposed to be button
* component - string - What component MUIListItem is supposed to be
* icon - component - Icon component for rendering icon
* link - bool - Tells if this element should be shown as link text to user
* text - string - Main text for this item
* handleItemClick - function - Function for onclick event
* role - string - Accessiblity role for this item element
* divider - bool - Should this element use divider below itself

## ServiceItem
ServiceItem is a component that represents a service. It is a list item that takes the user to service page on click. ServiceItem uses **SimpleListItem** to create the base component for itself.
### Props
* service - object - Service object received from backend API

## UnitItem
UnitItem is a component that represents a unit to user. It is a list item that takes the user to unit page and displays relative data such as name, distance and accessibility information of the unit. UnitItem uses **ResultItem** to create the base component for itself.
### Props
* unit - object - Unit object received from backend API
* onClick - function - OnClick event for the item that replaces the base functionality of moving user to detail page.