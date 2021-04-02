# Adding Actions to the Host Reducer

To add actions to the host reducer there are two files you *may* need to edit depending on if you need to execute side effects, change the application state, or both.

## Executing side effects with your action
1. open `frontend/src/contexts/HostContext/hostReducerMiddleware.js`
2. add a case to the switch, with the case type matching the type your dispatch function will send
3. define a function before the exported function to perform the side effect you need to perform
4. in your case call your new function and add a break on the next line (or a return if you need to make sure that your action doesn't reach the hostReducer)

## Updating application state with your action
1. open `frontend/src/contexts/HostContext/HostReducer.js`
2. add a case to the switch, with the case type matching the type your dispatch function will send
3. define a function before the exported function to perform the state update you need to perform
4. in your case return the output of calling you new function

**If you need to cause a side effect and update state you will need to do both of the above**


