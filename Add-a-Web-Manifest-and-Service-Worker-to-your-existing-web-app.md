## Adding a Web Manifest

- Tap the PWABuilder icon on the right side of the VSCode Window.
- Tap the + icon on the Web Manifest view
- Fill out the form that opens with your desired information and tap "Submit Manifest Options".
- Your manifest will be generated and the `link` tag will be added to your index.html, registering your Web Manifest.

## Adding a Service Worker
We use [Workbox](https://developers.google.com/web/tools/workbox/) to generate a Service Worker.

- Tap the PWABuilder icon on the right side of the VSCode Window
- Tap the + icon on the Web Manifest view
- The Workbox CLI will be installed and will run `workbox wizard`. This command is used to learn about the structure of your PWA for [pre-caching](https://developers.google.com/web/tools/workbox/modules/workbox-precaching#what_is_precaching). Follow the prompts
- After filling out the prompts, Workbox will generate a Service Worker for you and add the register code to your index.html
- Be sure to check out the Workbox docs link in the notification that will show after the Service Worker has been generated