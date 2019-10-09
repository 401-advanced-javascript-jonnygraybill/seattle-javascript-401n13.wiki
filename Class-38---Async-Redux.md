## Async Redux

### Actions

* When you call an asynchronous API, there are two crucial moments in time: the moment you start the call, and the moment when you receive an answer (or a timeout).

* Each of these two moments usually require a change in the application state; to do that, you need to dispatch normal actions that will be processed by reducers synchronously. Usually, for any API request you'll want to dispatch at least three different kinds of actions:

* An action informing the reducers that the request began.

* The reducers may handle this action by toggling an isFetching flag in the state. This way the UI knows it's time to show a spinner.

* An action informing the reducers that the request finished successfully.

* The reducers may handle this action by merging the new data into the state they manage and resetting isFetching. The UI would hide the spinner, and display the fetched data.

* An action informing the reducers that the request failed.

* The reducers may handle this action by resetting isFetching. Additionally, some reducers may want to store the error message so the UI can display it.

* You may use a dedicated status field in your actions:

```javascript
{ type: 'FETCH_POSTS' }
{ type: 'FETCH_POSTS', status: 'error', error: 'Oops' }
{ type: 'FETCH_POSTS', status: 'success', response: { ... } }
```

* Or you can define separate types for them:

```javascript
{ type: 'FETCH_POSTS_REQUEST' }
{ type: 'FETCH_POSTS_FAILURE', error: 'Oops' }
{ type: 'FETCH_POSTS_SUCCESS', response: { ... } }
```

* Choosing whether to use a single action type with flags, or multiple action types, is up to you. It's a convention you need to decide with your team. Multiple types leave less room for a mistake, but this is not an issue if you generate action creators and reducers with a helper library like redux-actions. Whatever convention you choose, stick with it throughout the application.