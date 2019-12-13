# React Testing and Deployment

## [Static Rendering - Enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)
- Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components

      `shallow(node[, options]) => ShallowWrapper`
- ShallowWrapper: The wrapper instance around the rendered output

## [Shallow Mounting - Enzyme](https://airbnb.io/enzyme/docs/api/render.html)
- Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure

## [Full Mounting - Enzyme](https://airbnb.io/enzyme/docs/api/mount.html)
- Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components
- This means that it must be run in an environment that at least “looks like” a browser environment
- Unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM

      `mount(node[, options]) => ReactWrapper`

## [Snapshot Testing](https://jestjs.io/docs/en/snapshot-testing)
- Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly
- A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test
   - The test will fail if the two snapshots do not match
- The snapshot artifact should be committed alongside code changes, and reviewed as part of your code review process
- Jest uses pretty-format to make snapshots human-readable during code review
- jest --updateSnapshot

## [Deploying React Apps to AWS Cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
- Setting up app

      `npm install -g create-react-app
       create-react-app my-shiny-app`

- The first draft of our CloudFormation template will just consist of the S3 bucket we will need to host our application
- To meet the CDN requirement we will use Amazon’s CDN, CloudFront
   - We can use CloudFront and configure it to serve files from our S3 bucket by creating another resource config YAML object under Resources
- To run the React npm build script we need a node environment with npm installed
   - use CodeBuild
   - Configuring CodeBuild is similar to CloudFormation, all you need is a YAML file which CodeBuild refers to as a build spec file

## [CI in React/AWS](https://medium.com/@kyle.galbraith/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)
- Configure GitHub and AWS Communication
   - Generate a personal access token by completing the following steps from within GitHub
- The first thing we need to provision is CodePipeline

## Additional Resources
- [Selenium](https://selenium.dev/)
- [Web Driver](https://webdriver.io/)
- [Nightmare](http://www.nightmarejs.org/)

## Bookmark
- [Styleguidist](https://react-styleguidist.js.org/docs/getting-started.html)
- [Enzyme](https://airbnb.io/enzyme/docs/api/)
- [Nightmare](http://www.nightmarejs.org/)
- [AWS](https://aws.amazon.com/)