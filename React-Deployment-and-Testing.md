# React Testing and Deployment
## Summary (and class notes)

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

### Resources
- [Static Rendering - Enzyme](https://airbnb.io/enzyme/docs/api/render.html)
- [Shallow Mounting](https://airbnb.io/enzyme/docs/api/shallow.html)
- [Full Mounting](https://airbnb.io/enzyme/docs/api/mount.html)
- [Snapshot Testing](https://jestjs.io/docs/en/snapshot-testing)
- [Deploying React Apps with AWS Cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
- [CI in React/AWS](https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)
- [Selenium](https://www.seleniumhq.org/)
- [Web Driver](https://webdriver.io/)
- [Nightmare](http://www.nightmarejs.org/)

#### Bookmark
- [Enzyme](https://airbnb.io/enzyme/docs/api/)
- [Nightmare](http://www.nightmarejs.org/)
- [AWS](https://aws.amazon.com/)