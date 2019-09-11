### State

* React components can, and often do, have state. State can be anything, but think of things like whether a user is logged in or not and displaying the correct username based on which account is active. Or an array of blog posts. Or if a modal is open or not and which tab within it is active. React components with state render UI based on that state. When the state of components changes, so does the component UI. That makes understanding when and how to change the state of your component important.

* setState() is the only legitimate way to update state after the initial state setup. Let’s say we have a search component and want to display the search term a user submits.

```JavaScript
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}
```

  * We’re passing an empty string as a value and, to update the state of searchTerm, we have to call setState().

```JavaScript
setState({ searchTerm: event.target.value })
```

* This is basically kicking off a process that React calls reconciliation. The reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state. When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state). This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree. React knows which changes to implement and will only update the parts of the DOM where necessary. 

* In summation:
  * We have a search component that displays a search term
  * That search term is currently empty
  * The user submits a search term
  * That term is captured and stored by setState as a value
  * Reconciliation takes place and React notices the change in value
  * React instructs the search component to update the value and the search term is merged in