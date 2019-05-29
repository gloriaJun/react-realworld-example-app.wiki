- https://www.learnstorybook.com/

## Setup

### Install Dependencies

```bash
yarn add -D @storybook/react babel-loader @babel/core
```

### Add npm script

```bash
{
  "scripts": {
    "storybook": "start-storybook",
    "storybook:build": "build-storybook -c .storybook"
  }
}
```

### config file

`.storybook/config.js`
```javascript
import { configure } from '@storybook/react';

const req = require.context('../stories', true, /.stories.js$/);

function loadStories() {
  req.keys().forEach(filename => req(filename));
}

configure(loadStories, module);
```

### Addons

```bash
yarn add -D @storybook/addon-knobs @storybook/addon-actions @storybook/addon-links
```

#### config file

`.storybook/addons.js`
```javascript
import '@storybook/addon-actions/register';
import '@storybook/addon-knobs/register';
import '@storybook/addon-links/register';
```

