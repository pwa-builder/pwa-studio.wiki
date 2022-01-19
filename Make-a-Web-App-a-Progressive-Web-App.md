Have a Web App that you want to make a PWA? All it takes is a few button clicks! All Progressive Web Apps should have a Web Manifest and a Service Worker to be considered ready for app stores and [installable from the browser](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Installable_PWAs)

## Adding a Web Manifest
### Tap the PWABuilder icon on the right side of the VSCode Window.

### Tap the `Generate Manifest` button
![Screenshot of the validation panel showing the current opened app is not a PWA](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/not-a-pwa-validation.png)

### Fill out the form that opens with your desired information and tap "Submit Manifest Options".
![Screenshot of the manifest form](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/manifest-form.png)

### Your manifest will be generated and the `link` tag will be added to your index.html, registering your Web Manifest.
![A screenshot of the link to the manifest json file in your HTML](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/manifest-link.png)

## Adding a Service Worker
We use [Workbox](https://developers.google.com/web/tools/workbox/) to generate a Service Worker.

### Tap the PWABuilder icon on the right side of the VSCode Window

### Tap the `Generate Service Worker` button
![Screenshot of the validation panel showing the current opened app is not a PWA](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/sw-button.png)

### Choose a basic or advanced Service Worker
The basic Service Worker will work for most cases and will ensure your PWA works offline. If you want to add your own code to your service worker, choose the advanced option.
![A screenshot of the service worker prompt](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/service-worker-question.png)

### The Workbox CLI will be installed and will run `workbox wizard`. This command is used to learn about the structure of your PWA for [pre-caching](https://developers.google.com/web/tools/workbox/modules/workbox-precaching#what_is_precaching). Follow the prompts.
![A screenshot of the Workbox Wizard command running](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/workbox-wizard.png)

- After filling out the prompts, Workbox will generate a Service Worker for you and add the register code to your index.html
![A screenshot of the Service Worker register script](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/sw-register.png)

- Be sure to check out the [Workbox docs link](https://developers.google.com/web/tools/workbox/modules/workbox-cli#setup_and_configuration) in the notification that will show after the Service Worker has been generated
![A screenshot of the docs notification](https://github.com/pwa-builder/pwabuilder-vscode/blob/main/resources/workbox-docs.png)