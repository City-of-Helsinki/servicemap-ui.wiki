# Design decisions
## Map
### Map - Markers
Make markers and clusters same size so clusters don't overshadow markers. Also both need to be bigger than transit markers since we want unit markers to be more recognizable on map. 07.02.2020

## Settings
We decided to remove Close-button from settings snackbar because people assumed it closed whole settings window rather than snackbar itself. Also we decided that this wouldn't cause problems since user at this point would be leaving settings or if they decide to change settings snackbar would disappear. 07.02.2020

## Unit
Unit page sticky elements should have only tabs-element. This because on devices with smaller heights usable area get too small. 07.02.2020
### Unit - Services and Events
Unit's events moved to own page. Events were originally loaded gradually (10 at a time) by pressing button. This caused problems with screen readers and moving user's focus back to last list item was problematic especially with long fetch times.
- We decided to move unit's events to their own page. 20.01.2020
