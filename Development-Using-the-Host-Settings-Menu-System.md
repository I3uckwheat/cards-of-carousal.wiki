# Development Using the Host Settings Menu System
The Host Settings Menu system has been designed to make adding additional button/accordion sub-components of the settings menu as easy as possible. 

## Using OptionButton and OptionList to build new settings menu sub-components


### OptionButton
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
import React, { useContext } from 'react';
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

### OptionList


## Using HostSettingsMenu to assemble a settings menu sub-screen
