*Shortcut for making a React fragment in React 16.5+ is <> </>

Enzyme and Enzyme-adapter-react-16

setupTests.js
```
import Enzyme, {shallow, render, mount} from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({ adapter: new Adapter() });

global.shallow = shallow;
global.render = render;
global.mount = mount;
global.rootDirectory = __dirname;
```

thing.test.js
```
import React from "react";
import renderer from "react-test-renderer";

import Thing from "filepath"
```
AWS S3 (like a bucket)

Cloud Front / Cloud Formation -> create a new stack

