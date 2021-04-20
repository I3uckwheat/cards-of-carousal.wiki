# Development Using the Host Settings Menu System
The Host Settings Menu system has been designed to make adding additional button/accordion sub-components of the settings menu as easy as possible. 

## Using OptionButton and OptionList to build new settings menu sub-components


### Making custom settings buttons with OptionButton
#### API
```js
<OptionButton isEnabled={bool} onEnabledClick={function} onDisabledClick={function}> children </OptionButton>
```
* The `isEnabled` prop sets the state of the button at any given time. The buttons state determines what function fires when the button is clicked and whether it appears greyed out (disabled) or in its full color (enabled).

* The `onEnabledClick` prop takes a callback that will be fired when the button is clicked if it is enabled.

* The `onDisabledClick` prop takes a callback that will be fired when the button is clicked if it is disabled.

* The `children` will set the text of the button.

#### Building a component that uses the OptionButton

The general pattern of settings sub-components that use the OptionButton is:
```js
import React from 'react';
import PropTypes from 'prop-types';

import OptionButton from './OptionButton';

const propTypes = {
  isEnabled: PropTypes.bool.isRequired,
  onDisabledClick: PropTypes.func.isRequired,
};

function ComponentName({ isEnabled, onDisabledClick }) {

  function doSomething() {}

  return (
    <OptionButton
      isEnabled={isEnabled}
      onEnabledClick={doSomething}
      onDisabledClick={onDisabledClick}
    >
      DO A THING
    </OptionButton>
  );
}

ComponentName.propTypes = propTypes;

export default ComponentName;
```

`isEnabled` and `onDisabledClick` will be supplied by HostSettingsMenu when the sub-component is built so that HostSettingsMenu can control the state of, and interactions between, different sub-components (like buttons being disabled when an accordion is open). The callback you provide for `onEnabledClick` and text provided for the children are the only points of customization available for OptionButtons with this system.

### Making custom settings accordions with OptionList
#### API
```js
    <OptionList
      listContent={['array', 'of', 'strings']}
      state={'current state'}
      onClick={function}
      onItemClick={function}
      openText="string displayed when state === 'open'"
      closedText="string displayed when state != 'open'"
    />
```
* The `listContent` prop takes an array of strings and when the accordion is open will render one button for each of the items in the array, with the string as its text content. 

* The `state` prop takes the current state in the form of a string. It will be 'open', 'enabled', or 'disabled'. Open corresponds to when the accordion is displaying the buttons referred to in the description of listContent. Enabled is when the accordion is not displaying it's button contents, but will if it is clicked. When disabled the OptionList will be greyed out and clicking it will **not** open itself.
 
* The `onClick` prop takes a callback which will be fired whenever the "main" button (the part of the OptionList that is displayed regardless of its state) is clicked.

* The `onItemClick` prop takes a callback which will be fired whenever one of the list item buttons are clicked. OptionList also passes the content of the corresponding list item as an argument into the function you give it.

* The `openText` prop takes a string which will be displayed on the main button of the OptionList when its state === 'open'.

* The `closedText` prop takes a string which will be displayed on the main button of the OptionList when its state != 'open'.

#### Building a component that uses the OptionList

The general pattern of settings sub-components that use the OptionList is:
```js
import React from 'react';
import PropTypes from 'prop-types';

import OptionList from './OptionList';

const propTypes = {
  accordionState: PropTypes.string.isRequired,
  onClickActions: PropTypes.shape({
    open: PropTypes.func.isRequired,
    enabled: PropTypes.func.isRequired,
    disabled: PropTypes.func.isRequired,
  }).isRequired,
};

function ComponentName({ accordionState, onClickActions }) {

  const accordionItems = ['foo', 'bar', 'baz'];

  function doSomething() {}

  return (
    <OptionList
      listContent={accordionItems}
      state={accordionState}
      onClick={onClickActions[accordionState]}
      onItemClick={doSomething}
      openText="EXAMPLE OPEN TEXT"
      closedText="EXAMPLE CLOSED TEXT"
    />
  );
}

ComponentName.propTypes = propTypes;

export default ComponentName;

```

`state` and `onClick` (sort of, see the note below) will be supplied by HostSettingsMenu when the sub-component is built so that HostSettingsMenu can control the state of, and interactions between, different sub-components (like clicking an inactive button closes an open accordion). Your custom accordion component will need to supply the listContent to be rendered, the function to be executed for each of the list item buttons, and the open/closed text that will be displayed on the main button. 

***
A note on the `onClick` alternative HostSettingsMenu will supply: onClickActions. Rather than passing in a function for `onClick`, HostSettingsMenu will pass an object with each possible state ('open', 'enabled', and 'disabled') as a key, and a function for the value of each of those keys. Each of these functions will correspond to the actions that HostSettignsMenu needs to take when a click is performed on the main button in its current state. In the `onClick` of OptionList in your custom accordion sub-component you get the corresponding function for the current state using the `onClickActions[state]` pattern so that OptionList has the appropriate `onClick` function at any given time. 
***

## Using HostSettingsMenu to assemble a settings menu sub-screen

Once you have made all of the custom settings buttons/accordions you need for your settings sub-screen it's time to assemble them!

HostSettingsMenu.js does **not** need to be edited as part of this process so long as you are building sub-components with the OptionButton or OptionList as designed.

Your sub-screen should take no props, and it will pass only one prop into HostSettingsMenu.

#### API
```js
<HostSettingsMenu settingsComponentList={[{ type: 'component type', component: TheComponentToBeRendered }]}
```

* `settingsComponentList` takes an array of objects which each have a "type" property stating if the component should be built as an accordion or as a button and a "component" property with the component that is to be rendered as the value.

#### Building a settings menu sub-screen
The general pattern of settings sub-screens that use HostSettingsMenu is simply:
```js
import React from 'react';

import HostSettingsMenu from './HostSettingsMenu';
import ButtonComponentOne from './SettingsSubComponents/ButtonComponentOne';
import AccordionComponentOne from './SettingsSubComponents/AccordionComponentOne';
import ButtonComponentTwo from './SettingsSubComponents/ButtonComponentTwo';

export default function mySettingsModal() {
  return (
    <HostSettingsMenu
      settingsComponentList={[
        { type: 'button', component: ButtonComponentOne },
        { type: 'accordion', component: AccordionComponentOne },
        { type: 'button', component: ButtonComponentTwo },
      ]}
    />
  );
}
```

That's all you need to do to build a settings sub-screen with this system! HostSettingsMenu will take care of the rest!

## Adding a new type of sub-component

If you are adding a new type of sub-component you *will* need to edit HostSettingsMenu.js. In HostSettingsMenu you will need to:

1. Create a `makePopulatedNewComponent()` function that will take your new component and pass to it any needed props that will come from HostSettignsMenu, such as state control if you want it to disable when an accordion is open.

2. Add a case to the `populatedComponents` switch for your new type so that it is rendered with your new `makePopulatedNewComponent` function.

## Why this system is needed

While I hope that you, dear future dev, find this system useful and easy to use (it saves you from having to deal with css at least!) I recognize that it's a bit complex. The largest reason for that is the design specs of this project called for interaction between sub-components (namely that when an accordion is open all other sub-components are disabled, and clicking anywhere outside of the open accordion closes it without triggering any other components). This necessitated having the state for components lifted up to a component (HostSettingsMenu) which would import all of the settings sub-components, manage their states dependent on the state of other components, and organize them into a proper settings menu.

## Common Errors

### cannot read property 'undefined' of undefined
If you get an error reading "cannot read property 'undefined' of undefined" and you see several propType errors being logged to your console double check that you gave the correct type to all accordion components in any settings menu sub-screens you've made.