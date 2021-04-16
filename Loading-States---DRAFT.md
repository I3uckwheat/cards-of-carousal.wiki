# Adding loading states to the application
There are two loading states. One for the `Host` and one for the `Player`. The loading state is an array of strings, and the strings will let the application know what is loading. They will also give us better control over how we display loading indicators, since we can have multiple things loading and it won't just be a `true` or `false` value. If the loading array contains the string `join-code`, the JoinCode component will know that a new code is being fetched and that it should display a loading indicator in the meantime. The rest of the application can ignore that string.

The following section will walk you through the process of adding the loading state for the **join code**, and can serve as an example for other loading states in the application.

## Example

### Adding a loading state for the Join Code
When the Host clicks the `SHUFFLE JOIN CODE` button, the `SHUFFLE_JOIN_CODE` action is dispatched. Currently there is only a case for this in `hostReducerMiddleware` since state didn't need to be updated originally. Now that we're updating the loading array in state, let's add a case for this in `HostReducer` as well.

Inside `HostReducer.js`, we can add this to the switch statement:
```js
case 'SHUFFLE_JOIN_CODE':
   return getJoinCode(state);
```

All we want `getJoinCode` to do is to return state with an updated `loading` array which contains a string that relates to what's loading. In this case it can be `'join-code'`.

```js
function getJoinCode(state) {
  return {
    ...state,
    loading: [...state.loading, 'join-code'],
  };
}
```

Now that `'join-code'` is inside the loading array, we can use this to display a loading indicator inside of `JoinCode.js`

--------------------

To make testing a little simpler, I won't import the HostContext directly into `JoinCode.js`. Instead, I'll pass down the `loading` array from state as a prop from `JoinCode`'s parent components since they're already using the HostContext.

In this example we can just look at `WinnerSelectScreen.js`, inside the `LeftPanel` component. We can pass down `state.loading` to `JoinCode`.

```js
<JoinCode loading={state.loading} code={lobbyID} />
```

And now inside of `JoinCode.js`, after updating propTypes to include the `loading` array, we can change this line:
```js
      <p className="join-code" data-testid="join-code">
        {code}
      </p>
```

to this:

```js
      <p className="join-code" data-testid="join-code">
        {loading.includes('join-code') ? <LoadingIndicator secondary /> : code}
      </p>
```

Now if the Host presses the `SHUFFLE JOIN CODE` button, we'll see the `<LoadingIndicator />` component in place of the join code:

<img src="https://user-images.githubusercontent.com/37381007/114954884-76dd6280-9e29-11eb-84f5-b572ac518286.png" width="200" />

---------------

There's one last thing we need to do. Right now the loading indicator will be stuck there, playing forever. We need to remove the `'join-code'` string from the loading array at some point. That would make most sense when the new join code is received and updated in state.

We can see that this happens inside of `HostReducer.js` in the `updateJoinCode` function. State is being updated here with the new join code:
```js
function updateJoinCode(state, { lobbyID }) {
  return {
    ...state,
    lobbyID
  };
}
```

We can simply add another line which removes `'join-code'` from the loading array:
```js
function updateJoinCode(state, { lobbyID }) {
  return {
    ...state,
    lobbyID,
    loading: state.loading.filter(
      (loadingValue) => loadingValue !== 'join-code', // Right here
    ),
  };
}
```

-------------

So now we have:
1. Hit the join code shuffling button and dispatch `SHUFFLE_JOIN_CODE`
2. Add `'join-code'` to the loading array in state
3. Display a loading indicator in the `JoinCode` component while `'join-code'` is in the loading array
4. Remove `'join-code'` from the loading array when the join code gets updated

Final Result:

<img src="https://user-images.githubusercontent.com/37381007/114956091-24517580-9e2c-11eb-8407-bafb2bb720cc.gif" width="500" />

<sub> Note: I added some code to disable the shuffle button while the code is loading to prevent multiple clicks </sub>

