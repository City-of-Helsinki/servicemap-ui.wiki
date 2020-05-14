# General
## Accessibility


# Views

## Home view
Entry-point with links to the important sections of the site. Main tool will be the search field from which users will look for data.

### Accessibility

### Design decisions

## Address view
Address view shows data divided into 2 sections with tabs. 
- Services for current address which shows most integral services (like schools, hospital etc) for people living in this address.
- Close-by - which shows a list of all units close to current address
### Accessibility
We are using tabs to divide information to give best browsing experience for screen readers.

### Design decisions
- Area tab will be moved to it's own view and address view will offer a link to it
- Add most common services tab for address view similar to old UI version

## Map view

Map view renders data to map using leaflet markers and polygons.

### Accessibility
Currently we've decided to keep map usable only for screen readers. Markers and polygons should not be focusable and should have aria-hidden so user cannot end up in map. Map container element should have informative text to describe that map cannot be used by screen readers

### Design decisions
- Make markers and clusters same size so clusters don't overshadow markers. Also both need to be bigger than transit markers since we want unit markers to be more recognizable on map. 07.02.2020

## Mobile map view

## Search view
Search view is the primary way for browsing data. Search view has 3 sections: units, addresses, and services. Search data is distributed to these sections and sections are shown as tabs.

### Accessibility
We decided to separate data into sections for easier browsing especially for screen readers. More information about the reasoning can be found in Unit view's accessibility section.

Tabs should have understandable aria-label texts explaining content more specifically ie. explaining that numbers in tabs are matches.

Settings info element's link should take user to settings page and move focus to title. Moving back from settings should take user back to search page and move focus to same settings link.

Search view should have a dynamic aria-live element for giving information about the search status to screen reader users.

Make sure search bar works according to SearchBar component's accessibility definitions.

Make sure pagination element works according to Pagination component's accessibility definitions.

### Design decisions

## Service view

## Settings

### Design decisions
- We decided to remove Close-button from settings snackbar because people assumed it closed whole settings window rather than snackbar itself. Also we decided that this wouldn't cause problems since user at this point would be leaving settings or if they decide to change settings snackbar would disappear. 07.02.2020

## Sidebar

## Unit view
Unit view lists the following details of a unit:
* Image
* Highlights
* Contact information
  - Address 
  - Opening hours
  - Phone numbers
  - Email address
  - Contact persons
  - Social media links
* E-services
* Unit description
* Service categories
* Accessibility shortcomings and information
* Events
* Reservable objects

### Accessibility
Main concern when creating unit view was how to divide unit data in more digestible chunks. After going through different iterations with the help of accessibility consultants we've decided on using tabs for dividing content. This gives screen readers good preview to incoming content by first selecting desired tab. Tabs also remove need for dynamic elements like accordion-elements. For accessibility's sake we want to keep the content as static as possible in order to avoid confusion for screen reader users.

Events and reservable objects required a new page for browsing data. Initially we tried using dynamic loading for these information sets. But it ended up becoming unusable for screen readers. We decided that a paginated listing was the best solution. Having 2 paginated lists within a single tab made the page hard to navigate with screen readers. In the end we decided the best solution would be showing only small amount of data and giving user option to start browsing data in a separate page. 
- Clicking "show more events/reservable objects"-button should take user to new browsing page and place focus on back button for easy navigation back. Browsing page's back button click should place focus back to relative "show more..." button so navigation can continue easily and screen reader user doesn't lose sense of direction

Checklist
- Ensure headings are in correct level orders

### Design decisions
Unit page sticky elements should have only tabs-element. This because on devices with smaller heights usable area get too small. 07.02.2020
#### Unit - Services and Events
Unit's events moved to own page. Events were originally loaded gradually (10 at a time) by pressing button. This caused problems with screen readers and moving user's focus back to last list item was problematic especially with long fetch times.
- We decided to move unit's events to their own page. 20.01.2020