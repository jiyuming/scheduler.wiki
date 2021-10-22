## storybook 
pass in propoerties to components

## classNames library
```javascript
var classNames = require("classnames");
  const dayClass = classNames({
    "day-list__item": true, // for all item
    "day-list__item--selected": props.selected, // all item + when selected
    "day-list__item--full": props.spots === 0 
```
## when a interviewer is selected, pass the state to InterviewerListItem compnent  ... to be continued
```javascript
selected={interviewer.id === props.interviewer}
// selected={interviewer.id === props.value}
// setInterviewer={e => props.setInterviewer(interviewer.id)}
setInterviewer={e => props.onChange(interviewer.id)}
```
