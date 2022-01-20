## Transform a [create-react-app](https://create-react-app.dev/) app to a PWA

While the Extension can work with any Web app, this is a walkthrough specific to a React app created with the create-react-app CLI. This same workflow should work with any app type or framework.

### Validate
- After generating your app with the create-react-app CLI, open your app in VSCode
- Tap the PWABuilder Icon on the left side of VSCode
- Check the status of your app. For a default create-react-app app, it will look something like this:

![A screenshot of the validation panel for our React app](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/react-validation.png)

As you can see, this shows that we have a Web Manifest, but not a Service Worker. Let's now add one.

### Add a Service Worker
- Tap the `Generate Service Worker` button in the Service Worker panel
- This will generate a Service Worker, for more info on this step check our [documentation](https://github.com/pwa-builder/pwabuilder-vscode/wiki/Make-a-Web-App-a-Progressive-Web-App#adding-a-service-worker)
- For our create-react-app app, the last step will be to change the Service Worker register code in your index.html to match the conventions of create-react-app. Modify that code to the following:

![A screenshot of our modified Service Worker register link using %PUBLIC_URL%](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/react-sw-link.png)

With your Service Worker added, your React app is now a PWA! Check our docs [here](https://github.com/pwa-builder/pwabuilder-vscode/wiki/Publish-your-PWA-to-the-web) on how to publish your PWA to the web with Azure Static Web Apps! Once your ready, you can also ship your PWA to the App Stores! [Check here](https://github.com/pwa-builder/pwabuilder-vscode/wiki/Package-your-PWA-for-the-app-stores!) to learn how.

## Vue, Angular etc 

For apps written in other frameworks, the above steps will be the same except for the Service Worker register link. We recommend following the standard build setup for your chosen framework.

