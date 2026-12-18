<p align="center"><img src="screenshots/icon.png" width="96" alt="API Forge app icon"></p>
<h1 align="center">API Forge</h1>
<p align="center"><b>Design REST APIs and test them against a mock server in your pocket.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="API Forge screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="API Forge screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="API Forge screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="API Forge screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="API Forge screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="API Forge screen 6"></p>

## About

API Forge is an API design studio for your phone. Sketch an endpoint in seconds: pick the method, path, status, latency and a JSON response that can use path parameters, query values, the request body and realistic fake data such as names, emails, dates and UUIDs.

The Console sends requests to a built-in mock server that matches routes with path parameters, simulates latency and returns your templated response, with a request history you can replay. The Export tab turns your design into an OpenAPI 3 spec, curl commands, fetch calls, or a starting Apigee proxy with an API-key check, spike arrest, one flow per route and a 404 fault.

No server, no account. Your designs stay on your device.

## Features

- Endpoint designer: method, path params, status, latency, JSON body
- Response templates with params, query, body and fake data
- Built-in mock server with route matching and replayable history
- Live JSON validation while you type
- Export to OpenAPI 3, curl and fetch
- Generate an Apigee proxy skeleton with policies
- Live 3D server rack with data packets

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/api-forge/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/api-forge.git
cd api-forge
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.apiforge` |
| Category keywords | REST, API design, mock server, OpenAPI, Swagger, Apigee, developer tools |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
