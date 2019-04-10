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
* data - object - Data object for item.
* icon - component - Icon component for rendering icon
* listId - string - Identifier string given by list to differentiate list id's from each other
* onClick - function - OnClick event for list item
