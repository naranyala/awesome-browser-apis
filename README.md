# Awesome Browser APIs

> A catalog of browser Web APIs, organized by function, with links to specifications, documentation, standardization status, and associated tools.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## Contents

- [DOM & Document](#dom--document)
- [Storage & Data](#storage--data)
- [Network & Communication](#network--communication)
- [Media & Graphics](#media--graphics)
- [Device & Hardware](#device--hardware)
- [Security & Privacy](#security--privacy)
- [User Interaction](#user-interaction)
- [Background & Scheduling](#background--scheduling)
- [PWA & Offline](#pwa--offline)
- [Web Components](#web-components)
- [Styling & Rendering](#styling--rendering)
- [Navigation & Routing](#navigation--routing)
- [AI & Machine Learning](#ai--machine-learning)
- [Experimental & Emerging](#experimental--emerging)
- [Deprecated & Legacy](#deprecated--legacy)
- [Tools & Resources](#tools--resources)
- [Learning & Documentation](#learning--documentation)

---

## Reading This List

Each API entry includes:

- **API name** — linked to MDN documentation
- **Standardization body** — W3C, WHATWG, WICG, Khronos, or IETF
- **Browser support** — approximate baseline support across major engines (Chromium, Gecko, WebKit)
- **Key interfaces** — primary JavaScript interfaces exposed to developers

**Status badges:**
| Badge | Meaning |
| ----- | ------- |
| `REC` | W3C Recommendation (stable standard) |
| `CR` | W3C Candidate Recommendation |
| `WD` | W3C Working Draft |
| `Living` | WHATWG Living Standard (continuously updated) |
| `CG` | WICG Community Group (incubation) |
| `Exp` | Experimental (behavior may change) |
| `Dep` | Deprecated or removed |

---

## DOM & Document

APIs for manipulating and querying the Document Object Model.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) | WHATWG Living | All | `Document`, `Element`, `Node`, `NodeList` | Core tree representation of HTML/XML documents |
| [HTML DOM API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API) | WHATWG Living | All | `HTMLElement`, `HTMLFormElement`, etc. | Element-specific interfaces for HTML elements |
| [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Shadow_DOM) | WHATWG Living | All | `ShadowRoot`, `Element.shadowRoot`, `Element.attachShadow()` | Encapsulated DOM subtree attached to an element |
| [Selection API](https://developer.mozilla.org/en-US/docs/Web/API/Selection_API) | WHATWG Living | All | `Selection`, `window.getSelection()` | Access and modify the user's current text selection |
| [Range API](https://developer.mozilla.org/en-US/docs/Web/API/Range) | WHATWG Living | All | `Range`, `Document.createRange()` | Represent a fragment of the document between two boundary points |
| [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) | WHATWG Living | All | `History`, `history.pushState()`, `history.replaceState()` | Manipulate the browser session history stack |
| [HTML Sanitizer API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API) | WHATWG Living | Chromium 109+, Gecko 119+ | `Sanitizer`, `new Sanitizer()` | Sanitize HTML strings to prevent XSS |
| [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API) | WHATWG Living | All | `DragEvent`, `DataTransfer`, `HTMLElement.draggable` | Transfer data via drag-and-drop between elements |
| [Fullscreen API](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API) | WHATWG Living | All | `Element.requestFullscreen()`, `document.fullscreenElement` | Display an element in fullscreen mode |
| [Picture-in-Picture API](https://developer.mozilla.org/en-US/docs/Web/API/Picture-in-Picture_API) | WICG CG | Chromium 71+, Gecko 117+ | `HTMLVideoElement.requestPictureInPicture()` | Detach video into a floating overlay window |
| [Document Picture-in-Picture API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Picture-in-Picture_API) | WICG CG | Chromium 111+ | `documentPictureInPicture.requestWindow()` | Open an always-on-top window with arbitrary HTML content |
| [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) | WHATWG Living | Chromium 114+, WebKit 17.4+ | `HTMLElement.popover`, `HTMLElement.showPopover()` | Declarative show/hide of overlay elements |
| [Invoker Commands API](https://developer.mozilla.org/en-US/docs/Web/API/Invoker_Commands_API) | WHATWG Living | Chromium 125+ | `HTMLButtonElement.invokerTarget`, `command` attribute | Declaratively associate buttons with target actions |
| [EditContext API](https://developer.mozilla.org/en-US/docs/Web/API/EditContext_API) | WICG CG | Chromium 126+ | `EditContext`, `TextFormat` | Build custom text editors with IME and accessibility support |
| [UI Events](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events) | WHATWG Living | All | `Event`, `FocusEvent`, `MouseEvent`, `KeyboardEvent` | Core event types for user interface interactions |
| [CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent) | WHATWG Living | All | `CustomEvent`, `CustomEventInit` | Create application-specific event objects with custom data |
| [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) | W3C WD | All | `IntersectionObserver`, `IntersectionObserverEntry` | Observe visibility of target elements within a root or viewport |
| [Resize Observer API](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver_API) | W3C WD | All | `ResizeObserver`, `ResizeObserverEntry` | Observe changes to an element's content or border box size |
| [MutationObserver API](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) | WHATWG Living | All | `MutationObserver`, `MutationRecord` | Observe additions, removals, and attribute changes in the DOM |
| [Reporting Observer API](https://developer.mozilla.org/en-US/docs/Web/API/ReportingObserver) | W3C WD | Chromium, Gecko 116+ | `ReportingObserver`, `Report` | Intercept browser-generated reports (deprecation, intervention) |
| [Idle Detection API](https://developer.mozilla.org/en-US/docs/Web/API/Idle_Detection_API) | WICG CG | Chromium, Android | `IdleDetector`, `userState`, `screenState` | Report when the user has not interacted for a configured time |

## Storage & Data

APIs for persisting, reading, and writing data within the browser.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) | WHATWG Living | All | `localStorage`, `sessionStorage`, `Storage` | Synchronous key-value string storage scoped to origin or tab |
| [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) | W3C REC | All | `IDBDatabase`, `IDBTransaction`, `IDBObjectStore` | Asynchronous transactional NoSQL database |
| [Cookie Store API](https://developer.mozilla.org/en-US/docs/Web/API/Cookie_Store_API) | WICG CG | Chromium 87+ | `cookieStore.get()`, `cookieStore.set()` | Promise-based API for reading and writing HTTP cookies |
| [Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache) | WHATWG Living | All | `Cache`, `caches.open()`, `CacheStorage` | Store `Request`/`Response` pairs for network caching |
| [Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API) | W3C REC | All (partial) | `navigator.storage.estimate()`, `navigator.storage.persist()` | Query storage quota and request persistent storage |
| [Storage Access API](https://developer.mozilla.org/en-US/docs/Web/API/Storage_Access_API) | WHATWG Living | Chromium 93+, WebKit 13.1+ | `Document.requestStorageAccess()`, `Document.hasStorageAccess()` | Grant third-party iframes access to unpartitioned cookies |
| [Related Website Sets (RWS)](https://developer.mozilla.org/en-US/docs/Web/Privacy/Privacy_sandbox/Related_website_sets) | WICG CG | Chromium 127+ | Manifest field `related_website_sets` | Define sets of related domains for cross-site cookie access |
| [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) | WICG CG | Chromium 86+ | `window.showOpenFilePicker()`, `FileSystemHandle` | Read, write, and save files via native file picker |
| [File API](https://developer.mozilla.org/en-US/docs/Web/API/File_API) | W3C WD | All | `File`, `FileList`, `Blob`, `FileReader` | Read file contents from `<input type="file">` or drag-and-drop |
| [File and Directory Entries API](https://developer.mozilla.org/en-US/docs/Web/API/File_and_Directory_Entries_API) | WICG CG | Chromium, Gecko | `FileSystemEntry`, `FileSystemDirectoryReader` | Access file/directory entries from drag-and-drop or paste |
| [Compression Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Compression_Streams_API) | WHATWG Living | All major | `CompressionStream`, `DecompressionStream` | Compress/decompress streams using `gzip`, `deflate`, `deflate-raw` |
| [Encoding API](https://developer.mozilla.org/en-US/docs/Web/API/Encoding_API) | WHATWG Living | All | `TextEncoder`, `TextDecoder`, `TextEncoderStream` | Convert between `USVString` and `Uint8Array` for various encodings |

## Network & Communication

APIs for data transfer between client, server, and other browsing contexts.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) | WHATWG Living | All | `fetch()`, `Request`, `Response`, `Headers` | Promise-based HTTP request/response API |
| [XMLHttpRequest API](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) | WHATWG Living | All | `XMLHttpRequest` | Legacy HTTP request API with progress and timeout support |
| [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket_API) | IETF RFC 6455 / WHATWG | All | `WebSocket`, `onmessage`, `send()` | Persistent bidirectional TCP connection |
| [EventSource / Server-sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) | WHATWG Living | All (except Edge) | `EventSource`, `onmessage` | Unidirectional server-to-client event stream over HTTP |
| [Beacon API](https://developer.mozilla.org/en-US/docs/Web/API/Beacon_API) | W3C REC | All | `navigator.sendBeacon()` | Send small HTTP payloads on page unload without delaying navigation |
| [Broadcast Channel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API) | WHATWG Living | All | `BroadcastChannel` | Send messages between browsing contexts (tabs, iframes, workers) on the same origin |
| [Channel Messaging API](https://developer.mozilla.org/en-US/docs/Web/API/Channel_Messaging_API) | WHATWG Living | All | `MessageChannel`, `MessagePort`, `postMessage()` | Create a two-way message port between browsing contexts |
| [WebTransport API](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API) | IETF Draft | Chromium 97+ | `WebTransport`, `WebTransportBidirectionalStream` | Client-server transport over HTTP/3 (QUIC) with datagrams and streams |
| [Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API) | WHATWG Living | All | `ReadableStream`, `WritableStream`, `TransformStream` | Construct and consume chunked data streams |
| [Insertable Streams for MediaStreamTrack](https://developer.mozilla.org/en-US/docs/Web/API/Insertable_Streams_for_MediaStreamTrack_API) | WICG CG | Chromium 94+ | `MediaStreamTrackProcessor`, `MediaStreamTrackGenerator` | Access raw media frames as streams for transformation |
| [WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) | W3C REC / IETF | All | `RTCPeerConnection`, `RTCDataChannel`, `MediaStream` | Peer-to-peer audio, video, and data with NAT traversal |
| [Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API) | W3C WD | Chromium, Gecko | `ReportingObserver`, `Report-To` header | Receive structured reports (deprecation, intervention, crash) from the browser |
| [Network Information API](https://developer.mozilla.org/en-US/docs/Web/API/Network_Information_API) | WICG CG | Chromium, Android | `navigator.connection`, `NetworkInformation` | Access network connection type and quality (effectiveType, downlink) |
| [Content Security Policy (CSP)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) | W3C REC | All | `Content-Security-Policy` header | Whitelist approved content sources to prevent XSS and injection |
| [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Permissions_Policy) | W3C REC | All | `Permissions-Policy` header | Enable/disable browser features and APIs at the document level |
| [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Permissions_Policy) | W3C REC | All | `Permissions-Policy` header | Enable/disable browser features and APIs at the document level |

## Media & Graphics

APIs for rendering visual content and processing audio/video.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) | WHATWG Living | All | `HTMLCanvasElement`, `CanvasRenderingContext2D` | Raster 2D drawing API |
| [OffscreenCanvas API](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas_API) | WHATWG Living | Chromium, Gecko | `OffscreenCanvas`, `transferToImageBitmap()` | Render Canvas off the main thread (usable in Workers) |
| [WebGL](https://developer.mozilla.org/en-US/docs/Web/WebGL_API) | Khronos REC | All | `WebGLRenderingContext`, `WebGL2RenderingContext` | 2D/3D rendering via OpenGL ES 2.0/3.0 |
| [WebGPU API](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API) | W3C CR | Chromium 113+, Gecko 130+ | `GPU`, `GPUDevice`, `GPURenderPipeline` | Low-overhead graphics and general-purpose GPU compute |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | W3C REC | All | `AudioContext`, `AudioNode`, `AudioBuffer` | Graph-based audio routing, processing, and synthesis |
| [WebCodecs API](https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API) | WICG CG | Chromium 94+ | `VideoEncoder`, `VideoDecoder`, `AudioEncoder`, `AudioDecoder` | Direct access to hardware media codecs for encode/decode |
| [MediaStream Recording API](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Recording_API) | W3C REC | All (partial) | `MediaRecorder`, `ondataavailable`, `Blob` | Record audio/video from a `MediaStream` to a `Blob` |
| [Media Source Extensions API](https://developer.mozilla.org/en-US/docs/Web/API/Media_Source_Extensions_API) | W3C REC | All | `MediaSource`, `SourceBuffer` | Append media segments to `<video>`/`<audio>` for adaptive streaming |
| [MediaStream Image Capture API](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Image_Capture_API) | W3C WD | Chromium, Android | `ImageCapture`, `PhotoCapabilities` | Capture still frames and control camera properties (zoom, exposure) |
| [Media Capabilities API](https://developer.mozilla.org/en-US/docs/Web/API/Media_Capabilities_API) | W3C WD | Chromium, Gecko | `navigator.mediaCapabilities.decodingInfo()` | Query whether the UA can decode/encrypt specific media configurations |
| [Media Session API](https://developer.mozilla.org/en-US/docs/Web/API/Media_Session_API) | WICG CG | Chromium, Gecko | `navigator.mediaSession`, `MediaMetadata` | Customize system media notifications and hardware playback controls |
| [Screen Capture API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Capture_API) | W3C WD | Chromium, Gecko 129+ | `navigator.mediaDevices.getDisplayMedia()` | Capture screen, window, or browser tab as a `MediaStream` |
| [Media Capture and Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Media_Capture_and_Streams_API) | W3C REC | All | `navigator.mediaDevices.getUserMedia()`, `MediaStream` | Access camera and microphone input |
| [WebVTT API](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API) | W3C REC | All | `VTTCue`, `VTTRegion`, `TextTrack` | Parse, render, and manipulate with Web Video Text Tracks |
| [SVG API](https://developer.mozilla.org/en-US/docs/Web/SVG) | W3C REC | All | `SVGSVGElement`, `SVGPathElement` | DOM interfaces for Scalable Vector Graphics elements |
| [Remote Playback API](https://developer.mozilla.org/en-US/docs/Web/API/Remote_Playback_API) | W3C CR | Chromium, Gecko | `HTMLMediaElement.remote`, `RemotePlayback` | Initiate and control media playback on remote devices (Cast, AirPlay) |
| [Audio Output Devices API](https://developer.mozilla.org/en-US/docs/Web/API/Audio_Output_Devices_API) | W3C WD | Chromium | `HTMLMediaElement.setSinkId()` | Select the audio output device (speaker, headphones) for media playback |
| [Encrypted Media Extensions (EME)](https://developer.mozilla.org/en-US/docs/Web/API/Encrypted_Media_Extensions_API) | W3C REC | All | `MediaKeySession`, `MediaKeys` | Manage digital rights (DRM) for encrypted media playback |

## Device & Hardware

APIs for accessing hardware sensors, peripherals, and devices.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) | W3C REC | All | `navigator.geolocation.getCurrentPosition()` | Obtain the device's geographic coordinates (GPS, Wi-Fi, IP-based) |
| [Battery Status API](https://developer.mozilla.org/en-US/docs/Web/API/Battery_Status_API) | W3C WD | Chromium, Gecko | `navigator.getBattery()`, `BatteryManager` | Monitor battery charge level and charging state |
| [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API) | W3C REC | Chromium, Gecko, Android | `navigator.vibrate()` | Trigger haptic feedback (device vibration motor) |
| [Device Orientation Events](https://developer.mozilla.org/en-US/docs/Web/API/Device_orientation_events) | W3C WD | All | `DeviceOrientationEvent`, `alpha`, `beta`, `gamma` | Report the physical orientation of the device (degrees) |
| [Device Motion Events](https://developer.mozilla.org/en-US/docs/Web/API/Device_orientation_events#device_motion) | W3C WD | All | `DeviceMotionEvent`, `acceleration`, `rotationRate` | Report device acceleration and rotation |
| [Sensor APIs](https://developer.mozilla.org/en-US/docs/Web/API/Sensor_APIs) | W3C CR | Chromium, Android | `Accelerometer`, `Gyroscope`, `AmbientLightSensor`, `Magnetometer` | Access low-level hardware sensors |
| [Screen Orientation API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Orientation_API) | W3C WD | All (mobile) | `screen.orientation.lock()`, `screen.orientation.type` | Lock or query the screen orientation state |
| [Screen Wake Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API) | WICG CG | Chromium, Android | `navigator.wakeLock.request('screen')` | Prevent the device screen from dimming or locking |
| [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API) | W3C WD | All | `navigator.getGamepads()`, `Gamepad`, `GamepadButton` | Access connected gamepad state (buttons, axes) |
| [Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API) | WICG CG | Chromium, Android | `navigator.bluetooth.requestDevice()`, `BluetoothRemoteGATTService` | Communicate with nearby Bluetooth Low Energy devices |
| [Web USB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API) | WICG CG | Chromium | `navigator.usb.requestDevice()`, `USBDevice` | Communicate with USB devices from the browser |
| [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) | WICG CG | Chromium | `navigator.serial.requestPort()`, `SerialPort` | Communicate with serial port devices (UART, RS-232) |
| [WebHID API](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API) | WICG CG | Chromium | `navigator.hid.requestDevice()`, `HIDDevice` | Communicate with Human Interface Devices beyond standard drivers |
| [Web NFC API](https://developer.mozilla.org/en-US/docs/Web/API/Web_NFC_API) | WICG CG | Chromium, Android | `NDEFReader`, `NDEFMessage` | Read and write NFC tags (NDEF format) at close proximity |
| [Web MIDI API](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API) | W3C WD | Chromium, Opera | `navigator.requestMIDIAccess()`, `MIDIAccess`, `MIDIMessageEvent` | Send and receive Musical Instrument Digital Interface messages |
| [Audio Session API](https://developer.mozilla.org/en-US/docs/Web/API/Audio_Session_API) | WICG CG | Safari, iOS | `navigator.audioSession`, `AudioSession` | Configure audio category (playback, ambient) for mobile devices |
| [Device Posture API](https://developer.mozilla.org/en-US/docs/Web/API/Device_Posture_API) | WICG CG | Android foldables | `navigator.devicePosture`, `DevicePosture` | Report the posture of foldable devices (folded, half-fold) |
| [WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API) | W3C WD | Chromium, Gecko (VR) | `navigator.xr.requestSession()`, `XRSession`, `XRFrame` | Access virtual reality (VR) and augmented reality (AR) hardware |
| [Proximity Sensor](https://developer.mozilla.org/en-US/docs/Web/API/Proximity_Events) | W3C WD | Firefox Android | `ProximitySensor`, `onreading` | Detect the distance (cm) between the device and an object |
| [Ambient Light Sensor](https://developer.mozilla.org/en-US/docs/Web/API/Ambient_Light_Sensor_API) | W3C WD | Chromium, Firefox Android | `AmbientLightSensor`, `illuminance` | Report ambient light level (lux) |

## Security & Privacy

APIs for authentication, encryption, and managing user consent.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) | W3C REC | All | `crypto.subtle`, `SubtleCrypto` | Low-level operations: encrypt, decrypt, sign, verify, digest, key generation |
| [Web Authentication API (WebAuthn)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API) | W3C REC / FIDO2 | All | `navigator.credentials.create()`, `navigator.credentials.get()` | Passwordless authentication using platform authenticators (biometrics, security keys) |
| [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) | W3C WD | Chromium, Gecko | `navigator.credentials.store()`, `PasswordCredential`, `FederatedCredential` | Store, retrieve, and mediate user login credentials |
| [Federated Credential Management (FedCM)](https://developer.mozilla.org/en-US/docs/Web/API/FedCM_API) | WICG CG | Chromium 125+ | `IdentityProvider`, `IdentityCredential` | Federated sign-in without third-party cookie access |
| [Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) | WICG CG | Chromium, Gecko 129+ | `trustedTypes.createPolicy()`, `TrustedHTML`, `TrustedScriptURL` | Enforce that only sanitized values are passed to XSS-prone sinks |
| [Permissions API](https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API) | WICG CG | All (partial) | `navigator.permissions.query()`, `PermissionStatus` | Query and observe the grant state of named permissions |
| [Permissions Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Permissions_Policy) | W3C REC | All | `Permissions-Policy` header | Enable/disable browser features and APIs at the document level |
| [Private State Token API](https://developer.mozilla.org/en-US/docs/Web/API/Private_State_Token_API) | Privacy Sandbox CG | Chromium 119+ | `privateToken.issue()`, `privateToken.redeem()` | Issue and redeem tokens for fraud detection without cross-site identifiers |
| [Attribution Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Attribution_Reporting_API) | Privacy Sandbox CG | Chromium 122+ | `Attribution-Reporting-Register-Source` header | Attribute ad clicks to conversions without third-party cookies |
| [Topics API](https://developer.mozilla.org/en-US/docs/Web/API/Topics_API) | Privacy Sandbox CG | Chromium 121+ | `document.browsingTopics()` | Fetch interest topics derived from browsing history for ad targeting |
| [Protected Audience API (FLEDGE)](https://developer.mozilla.org/en-US/docs/Web/API/Protected_Audience_API) | Privacy Sandbox CG | Chromium 124+ | `navigator.joinAdInterestGroup()`, `runAdAuction()` | Interest-group-based ad retargeting without cross-site tracking |

## User Interaction

APIs for receiving input from and presenting output to users.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API) | WICG CG | All (partial) | `navigator.clipboard.readText()`, `navigator.clipboard.writeText()` | Read from and write to the system clipboard (requires permission) |
| [Console API](https://developer.mozilla.org/en-US/docs/Web/API/console) | WHATWG Living | All | `console.log()`, `console.table()`, `console.time()` | Output messages to the browser's developer console |
| [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API) | W3C REC | All (desktop) | `Notification`, `Notification.requestPermission()` | Display native platform notifications |
| [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API) | W3C REC | All | `document.hidden`, `document.visibilityState` | Report whether the document is in the foreground, background, or hidden |
| [Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) | W3C REC | All | `PointerEvent`, `onpointerdown`, `onpointerup` | Unified input events from mouse, pen/stylus, and touch |
| [Pointer Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API) | W3C WD | All | `Element.requestPointerLock()`, `document.pointerLockElement` | Hide the cursor and deliver raw mouse movement deltas |
| [Touch Events](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events) | W3C REC | All (mobile) | `TouchEvent`, `Touch`, `ontouchstart` | Multi-touch input events (distinct from Pointer Events) |
| [Keyboard API](https://developer.mozilla.org/en-US/docs/Web/API/Keyboard_API) | WICG CG | Chromium | `navigator.keyboard.getLayoutMap()`, `Keyboard` | Query the physical keyboard layout and key positions |
| [Web Speech API — Recognition](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition) | WICG CG | Chromium, Safari | `SpeechRecognition`, `SpeechRecognitionResult` | Convert continuous speech input to text |
| [Web Speech API — Synthesis](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis) | W3C WD | All | `SpeechSynthesis`, `SpeechSynthesisUtterance` | Render text as spoken audio using system voices |
| [Web Share API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API) | WICG CG | Chromium, Safari, Android | `navigator.share()`, `navigator.canShare()` | Invoke the OS-native share target picker |
| [Contact Picker API](https://developer.mozilla.org/en-US/docs/Web/API/Contact_Picker_API) | WICG CG | Chromium, Android | `navigator.contacts.select()`, `ContactProperties` | Select contacts (name, email, phone, avatar) from the device address book |
| [EyeDropper API](https://developer.mozilla.org/en-US/docs/Web/API/EyeDropper_API) | WICG CG | Chromium, Edge | `EyeDropper`, `EyeDropper.open()` | Open a color-picker eyedropper tool over any screen content |
| [Barcode Detection API](https://developer.mozilla.org/en-US/docs/Web/API/Barcode_Detection_API) | WICG CG | Chromium, Android | `BarcodeDetector`, `BarcodeDetector.detect()` | Detect and decode barcode formats from `ImageBitmap` or `Blob` |
| [VirtualKeyboard API](https://developer.mozilla.org/en-US/docs/Web/API/VirtualKeyboard_API) | WICG CG | Chromium, Android | `navigator.virtualKeyboard`, `VirtualKeyboard` | Show, hide, and query the geometry of the on-screen virtual keyboard |
| [Ink API](https://developer.mozilla.org/en-US/docs/Web/API/Ink_API) | WICG CG | Chromium | `navigator.ink`, `InkPresenter` | Access stylus stroke data (pressure, tilt) |
| [Force Touch Events](https://developer.mozilla.org/en-US/docs/Web/API/Element:webkitforcechange_event) | Non-standard | Safari (macOS) | `webkitForce`, `FORCE_TOUCH_THRESHOLD` | Report the amount of pressure applied on a Force Touch trackpad |

## Background & Scheduling

APIs for executing code outside the main thread or when the page is not in focus.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) | W3C WD | All | `ServiceWorkerContainer`, `ServiceWorkerRegistration` | Scriptable proxy between app and network; intercepts fetch and manages caching |
| [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) | W3C WD | All (partial) | `PushManager`, `PushSubscription`, `PushEvent` | Subscribe to and receive server-initiated push messages |
| [Background Sync API](https://developer.mozilla.org/en-US/docs/Web/API/Background_Sync_API) | WICG CG | Chromium | `SyncManager`, `sync.register()` | Defer data synchronization until the UA has network connectivity |
| [Periodic Background Sync](https://developer.mozilla.org/en-US/docs/Web/API/Web_Periodic_Background_Synchronization_API) | WICG CG | Chromium, Android | `PeriodicSyncManager`, `periodicSync.register()` | Trigger background sync events at user-agent-defined intervals |
| [Background Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Background_Fetch_API) | WICG CG | Chromium | `BackgroundFetchManager`, `backgroundFetch.fetch()` | Perform large uploads/downloads independent of page lifecycle |
| [Content Index API](https://developer.mozilla.org/en-US/docs/Web/API/Content_Index_API) | WICG CG | Chromium, Android | `ContentIndex`, `contentIndex.add()` | Register URLs with metadata for offline content discovery |
| [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) | WHATWG Living | All | `Worker`, `DedicatedWorkerGlobalScope` | Run a script in a background thread with message-based communication |
| [SharedWorker API](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker) | WHATWG Living | Chromium, Gecko | `SharedWorker`, `SharedWorkerGlobalScope` | A single worker instance shared across multiple browsing contexts |
| [ServiceWorker Static Router API](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerStaticRouter_API) | WICG CG | Chromium 132+ | `staticRouter.navigate()` | Declarative routing for fetch events without waking the Service Worker |
| [Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API) | WICG CG | Chromium, Gecko 124+ | `navigator.locks.request()`, `LockManager` | Acquire exclusive locks on named resources across tabs and workers |
| [Prioritized Task Scheduling API](https://developer.mozilla.org/en-US/docs/Web/API/Prioritized_Task_Scheduling_API) | WICG CG | Chromium 94+ | `scheduler.postTask()`, `TaskController` | Schedule tasks with explicit priority, signal, and timeout |
| [Background Tasks API](https://developer.mozilla.org/en-US/docs/Web/API/Background_Tasks_API) | W3C WD | All | `window.requestIdleCallback()`, `IdleDeadline` | Schedule work during idle periods with a time deadline |

## PWA & Offline

APIs and specifications for building installable, offline-capable web applications.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Web App Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) | W3C WD | Chromium, Gecko, Safari 17.4+ | `manifest.json` file | JSON file declaring app metadata (name, icons, start URL, display mode) |
| [Web Share Target API](https://developer.mozilla.org/en-US/docs/Web/Manifest/share_target) | W3C WD | Chromium, Android | `share_target` manifest field | Register the PWA as a target for incoming shared content |
| [Badging API](https://developer.mozilla.org/en-US/docs/Web/API/Badging_API) | WICG CG | Chromium, Android | `navigator.setAppBadge()`, `navigator.clearAppBadge()` | Set or clear an application icon badge count |
| [Launch Handler API](https://developer.mozilla.org/en-US/docs/Web/API/Launch_Handler_API) | WICG CG | Chromium, Android | `launch_handler` manifest field | Configure how launch navigations are routed to existing PWA instances |
| [Window Controls Overlay API](https://developer.mozilla.org/en-US/docs/Web/API/Window_Controls_Overlay_API) | WICG CG | Chromium, macOS/Windows | `navigator.windowControlsOverlay`, `env(titlebar-area-x)` | Overlay HTML into the title bar area of an installed PWA |
| [File Handling API](https://developer.mozilla.org/en-US/docs/Web/Manifest/file_handlers) | WICG CG | Chromium, desktop | `file_handlers` manifest field | Register file extensions so the OS can open files directly in the PWA |
| [Protocol Handler API](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/registerProtocolHandler) | WHATWG Living | Chromium, Gecko | `navigator.registerProtocolHandler()` | Register the origin as a handler for a URL scheme (`web+`, `mailto:`) |
| [Payment Request API](https://developer.mozilla.org/en-US/docs/Web/API/Payment_Request_API) | W3C CR | Chromium, Gecko | `PaymentRequest`, `PaymentResponse` | Present a native payment sheet with saved cards and wallets |
| [Web-based Payment Handler API](https://developer.mozilla.org/en-US/docs/Web/API/Web-based_Payment_Handler_API) | WICG CG | Chromium | Payment app Service Worker | Handle payment authorization as a Service Worker |
| [Digital Credential API](https://developer.mozilla.org/en-US/docs/Web/API/Digital_Credential_API) | WICG CG | Chromium 127+ | `DigitalCredential` | Exchange cryptographically signed identity credentials at checkout |
| [App Shortcuts API](https://developer.mozilla.org/en-US/docs/Web/Manifest/shortcuts) | W3C WD | Chromium, Android | `shortcuts` manifest field | Define quick actions accessible from the OS home screen |
| [Declarative Link Capturing](https://developer.mozilla.org/en-US/docs/Web/Manifest/capture_links) | WICG CG | Chromium | `capture_links` manifest field | Open clicked links from the same origin within the installed PWA |
| [Tabbed API](https://developer.mozilla.org/en-US/docs/Web/Manifest/tab_strip) | WICG CG | Chromium | `tab_strip` manifest field | Display PWA with a native tab strip UI |
| [Url_handlers API](https://developer.mozilla.org/en-US/docs/Web/Manifest/url_handlers) | WICG CG | Chromium, desktop | `url_handlers` manifest field | Allow external URLs to launch the installed PWA directly |

## Web Components

APIs for creating encapsulated, reusable custom elements.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Custom Elements API](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements) | WHATWG Living | All | `customElements.define()`, `HTMLElement`, `connectedCallback()` | Register new HTML tag names with JavaScript behavior |
| [HTML `<template>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) | WHATWG Living | All | `HTMLTemplateElement`, `template.content` | Declare inert HTML markup cloned at runtime via `document.importNode()` |
| [Element Internals API](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals) | WHATWG Living | Chromium, Gecko | `HTMLElement.attachInternals()`, `ElementInternals` | Expose custom element state to form association, accessibility, and CSS |
| [CSS Construction: adoptedStyleSheets](https://developer.mozilla.org/en-US/docs/Web/API/Document/adoptedStyleSheets) | WHATWG Living | All | `Document.adoptedStyleSheets`, `CSSStyleSheet` | Share a single `CSSStyleSheet` instance across multiple shadow roots |
| [Slots API](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement) | WHATWG Living | All | `<slot>`, `slotchange` event, `HTMLSlotElement.assignedNodes()` | Distribute light DOM children into a shadow root's designated positions |
| [HTML Fenced Frame Element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFencedFrameElement) | WICG CG | Chromium 118+ | `<fencedframe>`, `FencedFrameConfig` | Embed privacy-isolated content with no cross-origin data access |

## Styling & Rendering

APIs for inspecting, generating, and manipulating visual rendering.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [CSS Object Model (CSSOM)](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model) | W3C WD | All | `CSSStyleDeclaration`, `element.style`, `getComputedStyle()` | Read and modify inline CSS styles as JavaScript objects |
| [CSSOM View API](https://developer.mozilla.org/en-US/docs/Web/API/CSSOM_View_API) | W3C WD | All | `element.getBoundingClientRect()`, `element.scrollTop`, `window.scroll()` | Geometric layout data and scroll control |
| [CSS Typed OM API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Typed_OM_API) | W3C WD | Chromium, Gecko | `CSSStyleValue.parse()`, `CSSUnitValue` | Represent CSS values as typed JavaScript objects |
| [CSS Custom Highlight API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API) | WICG CG | Chromium, WebKit 17.4+ | `Highlight`, `HighlightRegistry`, `CSS.highlights` | Apply CSS styling to arbitrary DOM ranges without adding elements |
| [CSS Painting API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Painting_API) | W3C WD | Chromium | `registerPaint()`, `PaintWorkletGlobalScope` | Define custom images for use in CSS properties (`background-image`) |
| [CSS Properties and Values API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Properties_and_Values_API) | W3C WD | Chromium | `CSS.registerProperty()`, `@property` | Register custom CSS properties with type syntax, initial values, and inheritance |
| [CSS Font Loading API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Font_Loading_API) | W3C WD | All | `FontFace`, `FontFaceSet`, `document.fonts.ready` | Load, monitor, and apply web fonts programmatically |
| [View Transitions API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API) | WICG CG | Chromium 111+, Gecko (SPAs) | `document.startViewTransition()`, `ViewTransition` | Create animated cross-fade and transform transitions between DOM states |
| [Geometry Interfaces](https://developer.mozilla.org/en-US/docs/Web/API/Geometry_Interfaces) | W3C WD | All | `DOMPoint`, `DOMRect`, `DOMMatrix`, `DOMQuad` | Math primitives for 2D/3D coordinate and transformation calculations |
| [Visual Viewport API](https://developer.mozilla.org/en-US/docs/Web/API/Visual_Viewport_API) | W3C WD | All | `window.visualViewport`, `VisualViewport` | Query and observe the visual viewport's size, offset, and scale (pinch-zoom) |
| [CSS Fragmentation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Fragmentation) | W3C CR | All | `break-before`, `break-after`, `break-inside` | Control page/column/region breaks for paged and fragmented media |
| [Scroll-driven Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Scroll-driven_animations) | W3C WD | Chromium 115+ | `animation-timeline: scroll()`, `ScrollTimeline` | Drive CSS animations based on scroll progress in a scroll container |
| [CSS Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Anchoring) | WICG CG | Chromium 125+ | `anchor()`, `anchor-name`, `position-anchor` | Position an element relative to another element declaratively in CSS |

## Navigation & Routing

APIs for controlling page navigation, URL matching, and routing.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) | WHATWG Living | Chromium 102+ | `navigation.navigate()`, `navigation.intercept()` | Unified API for same- and cross-document navigations with intercept capability |
| [URL Pattern API](https://developer.mozilla.org/en-US/docs/Web/API/URLPattern_API) | WICG CG | Chromium 95+, Gecko 129+ | `URLPattern`, `urlPattern.test()` | Match URLs against a template (path params, wildcards, regex) |
| [URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL_API) | WHATWG Living | All | `URL`, `URLSearchParams`, `URL.canParse()` | Parse, construct, and serialize URL strings |
| [URL Fragment Text Directives](https://developer.mozilla.org/en-US/docs/Web/API/URL_Fragment_Text_Directives) | WICG CG | Chromium | `#:~:text=fragment` in URL | Scroll to and highlight text in the page via URL fragment |
| [Speculation Rules API](https://developer.mozilla.org/en-US/docs/Web/API/Speculation_Rules_API) | WICG CG | Chromium 108+ | `<script type="speculationrules">` | Declare prefetch and prerender rules for next navigations |
| [Portals API](https://developer.mozilla.org/en-US/docs/Web/API/Portals_API) | WICG CG | Chromium (deprecated) | `HTMLPortalElement`, `portal.activate()` | Preload a page and activate it with a seamless transition (being replaced) |

## AI & Machine Learning

APIs exposing on-device machine learning models for browser use.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Web Neural Network API (WebNN)](https://developer.mozilla.org/en-US/docs/Web/API/WebNN_API) | W3C WD | Chromium (flag), Intel | `MLContext`, `MLGraphBuilder`, `MLOperand` | Execute pre-built ML models (ONNX) accelerated by NPUs, GPUs, or CPUs |
| [Summarizer API](https://developer.mozilla.org/en-US/docs/Web/API/Summarizer_API) | WICG Incubation | Chromium 135+ (flag) | `Summarizer`, `window.summarizer.create()` | Generate abstractive text summaries using an on-device generative model |
| [Translator API](https://developer.mozilla.org/en-US/docs/Web/API/Translator_API) | WICG Incubation | Chromium 126+ (flag) | `Translator`, `window.translation.createTranslator()` | Translate text between languages using a locally downloaded model |
| [Language Detection API](https://developer.mozilla.org/en-US/docs/Web/API/LanguageDetection_API) | WICG Incubation | Chromium 126+ (flag) | `LanguageDetector`, `detectLanguage()` | Determine the BCP 47 language tag of a text string |
| [Writer API (Prompt API)](https://developer.mozilla.org/en-US/docs/Web/API/Writer_API) | WICG Incubation | Chromium 134+ (flag) | `Writer`, `window.writer.create()` | Generate, rewrite, and transform text using an on-device language model |
| [Helper API (AI Chooser)](https://developer.mozilla.org/en-US/docs/Web/API/Helper_API) | WICG Incubation | Chromium 135+ (flag) | `Helper`, `window.helper.create()` | Present an AI model prompt chooser UI for consistent user experience |

## Experimental & Emerging

APIs that are incubating, behind flags, or implemented in limited browsers.

| API | Spec | Support | Key Interfaces | Description |
| --- | ---- | ------- | -------------- | ----------- |
| [Fenced Frame API](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_Frame_API) | WICG CG | Chromium 118+ | `HTMLFencedFrameElement` | Embed content with strict privacy isolation (no cross-origin data) |
| [Shared Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Shared_Storage_API) | WICG CG | Chromium 107+ | `sharedStorage.set()`, `SharedStorageWorklet` | Store cross-origin data accessible only via worklet for Privacy Sandbox |
| [Viewport Segments API](https://developer.mozilla.org/en-US/docs/Web/API/Viewport_Segments_API) | WICG CG | Chromium (foldables) | `window.visualViewport.segments` | Report the number and geometry of segments on foldable device screens |
| [Window Management API](https://developer.mozilla.org/en-US/docs/Web/API/Window_Management_API) | WICG CG | Chromium, Gecko | `windowPlacement` permission, `ScreenDetails` | Enumerate and place windows across multiple physical displays |
| [Local Font Access API](https://developer.mozilla.org/en-US/docs/Web/API/Local_Font_Access_API) | WICG CG | Chromium | `Window.queryLocalFonts()` | Enumerate the user's locally installed font families |
| [InputDeviceCapabilities API](https://developer.mozilla.org/en-US/docs/Web/API/InputDeviceCapabilities) | WICG CG | Chromium | `InputDeviceCapabilities`, `PointerEvent.sourceCapabilities` | Report capabilities of the input device that dispatched a pointer event |
| [No-Vary-Search](https://developer.mozilla.org/en-US/docs/Web/API/No-Vary-Search_API) | WICG CG | Chromium 121+ | `No-Vary-Search` header / `no-vary-search` cache key | Control how request differences affect cache matching |
| [WebDriver Protocol](https://developer.mozilla.org/en-US/docs/Web/WebDriver) | W3C REC | All | HTTP endpoints | Remote control interface for browser automation |

## Deprecated & Legacy

APIs that are deprecated, non-standard, restricted, or removed from browsers.

| API | Status | Replaced By | Description |
| --- | ------ | ----------- | ----------- |
| [WebVR API](https://developer.mozilla.org/en-US/docs/Web/API/WebVR_API) | **Removed** | [WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API) | Legacy API for VR headsets |
| [AppCache (Application Cache)](https://developer.mozilla.org/en-US/docs/Web/HTML/Using_the_application_cache) | **Removed** | [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) | Declarative caching via `manifest` attribute |
| [Mutation Events](https://developer.mozilla.org/en-US/docs/Web/API/MutationEvent) | **Deprecated** | [MutationObserver API](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) | Synchronous DOM-change events that blocked the main thread |
| [Document.execCommand](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand) | **Deprecated** | [EditContext API](https://developer.mozilla.org/en-US/docs/Web/API/EditContext_API) | Execute editing operations (bold, copy, insertHTML) |
| [Synchronous XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Synchronous_and_Asynchronous_Requests) | **Deprecated** | Asynchronous XHR / [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) | Blocking requests on the main thread |
| [SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) (original) | **Restricted** | SharedArrayBuffer with `Cross-Origin-Opener-Policy` / `Cross-Origin-Embedder-Policy` | Shared memory across workers (restricted after Spectre) |
| [document.domain setter](https://developer.mozilla.org/en-US/docs/Web/API/Document/domain) | **Being Removed** | [PostMessage / Channel Messaging](https://developer.mozilla.org/en-US/docs/Web/API/Channel_Messaging_API) | Relax same-origin for subdomains |
| [WebOTP API](https://developer.mozilla.org/en-US/docs/Web/API/WebOTP_API) | **Limited** | WebOTP not widely adopted | Read one-time passcodes from SMS messages |

---

## Tools & Resources

### Browser Support & Compatibility

| Tool | Description |
| ---- | ----------- |
| [Can I use](https://caniuse.com/) | Browser support tables for Web platform features |
| [MDN Browser Compatibility Data](https://github.com/mdn/browser-compat-data) | JSON dataset powering the compatibility tables on MDN |
| [Web Platform Tests (wpt)](https://github.com/web-platform-tests/wpt) | Cross-browser test suite for Web specifications |
| [WPT Live](https://wpt.live/) | Run Web Platform Tests in any browser |
| [WPT Fyi](https://wpt.fyi/) | Test results dashboard across browser engines |
| [Chromium Dashboard](https://chromestatus.com/) | Track feature development and milestones in Chromium |
| [WebKit Feature Status](https://webkit.org/status/) | Track specification implementation status in WebKit/Safari |
| [Mozilla Standards Positions](https://mozilla.github.io/standards-positions/) | Mozilla's position on proposed Web specifications |

### Feature Detection & Polyfills

| Tool | Description |
| ---- | ----------- |
| [Modernizr](https://modernizr.com/) | JavaScript library that detects HTML5/CSS3 feature support in the browser |
| [Browser Features](https://github.com/Endi1/browser-features) | Detect browser features via JavaScript without external dependencies |
| [core-js](https://github.com/zloirock/core-js) | Standard JavaScript polyfill library (ECMAScript features) |
| [Polyfill Library](https://github.com/polyfillpolyfill/polyfill-library) | Service that serves polyfills conditional on User-Agent |
| [Web Components Polyfills](https://github.com/webcomponents/polyfills) | Polyfills for Custom Elements v1, Shady DOM/Shady CSS, and ES modules |
| [es-module-shims](https://github.com/nicolo-ribaudo/es-module-shims) | Polyfill for import maps and dynamic `import()` in browsers without support |
| [Browserslist](https://github.com/browserslist/browserslist) | Configuration for sharing target browser queries across build tools |

### Libraries & Wrappers

| Library | API(s) Covered | Description |
| ------- | -------------- | ----------- |
| [Workbox](https://developer.chrome.com/docs/workbox/) | Service Worker, Cache API | Service Worker toolkit for caching strategies and precaching |
| [idb](https://github.com/jakearchibald/idb) | IndexedDB | Promise-based wrapper around IndexedDB |
| [localForage](https://github.com/localForage/localForage) | IndexedDB, Web Storage | Async key-value store API using IndexedDB |
| [idb-keyval](https://github.com/jakearchibald/idb-keyval) | IndexedDB | Promise-based key-val store built on IndexedDB |
| [Dexie.js](https://dexie.org/) | IndexedDB | IndexedDB wrapper with a promise-based API |
| [Comlink](https://github.com/GoogleChromeLabs/comlink) | Web Workers | RPC abstraction to make Web Workers behave like local objects |
| [Tone.js](https://tonejs.github.io/) | Web Audio API | Framework for interactive music and audio synthesis |
| [Howler.js](https://howlerjs.com/) | Web Audio API, HTML5 Audio | Audio library with Web Audio fallback to HTML5 Audio |
| [Three.js](https://threejs.org/) | WebGL, WebGPU | 3D graphics rendering engine with scene graph and materials |
| [PixiJS](https://pixijs.com/) | WebGL, Canvas | 2D rendering engine with sprite and particle support |
| [Babylon.js](https://babylonjs.com/) | WebGL, WebGPU | 3D engine with physics, materials, and GUI tools |
| [Fabric.js](https://fabricjs.com/) | Canvas API | Interactive object model on top of Canvas 2D |
| [PeerJS](https://peerjs.com/) | WebRTC | Simplified peer-to-peer data channel and media stream connections |
| [Houdini Tools](https://houdini.glitch.me/) | CSS Houdini APIs | Polyfills and demos for CSS Painting API, Layout API, and Animation Worklet |

### Browser Protocols & Automation

| Tool | Description |
| ---- | ----------- |
| [Chrome DevTools Protocol (CDP)](https://chromedevtools.github.io/devtools-protocol/) | Protocol for instrumenting and inspecting Chromium browsers |
| [Puppeteer](https://pptr.dev/) | Node.js library to control headless/headful Chrome over DevTools Protocol |
| [Playwright](https://playwright.dev/) | Cross-browser automation (Chromium, Gecko, WebKit) with unified API |
| [Selenium WebDriver](https://www.selenium.dev/documentation/webdriver/) | Browser automation using the W3C WebDriver standard |
| [WebDriver Standard](https://w3c.github.io/webdriver/) | W3C specification for remote control of browser instances |
| [WebExtensions API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions) | Browser extension API set (Chrome, Firefox, Safari, Edge) |

### TypeScript & Type Definitions

| Tool | Description |
| ---- | ----------- |
| [TypeScript lib.dom.d.ts](https://github.com/microsoft/TypeScript/blob/main/src/lib/dom.generated.d.ts) | Built-in TypeScript type definitions for DOM and Web APIs |
| [TypeScript lib.webworker.d.ts](https://github.com/microsoft/TypeScript/blob/main/src/lib/webworker.generated.d.ts) | Type definitions for Service Worker and Web Worker APIs |
| [TypeScript lib dom assist](https://github.com/microsoft/TypeScript-DOM-lib-generator) | Generator that produces `lib.dom.d.ts` from Web IDL specifications |
| [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) | Community-contributed type definitions for libraries wrapping browser APIs |

---

## Learning & Documentation

### Specifications & Standards Bodies

| Body | Role | Resources |
| ---- | ---- | --------- |
| [WHATWG](https://whatwg.org/) | Maintains living standards for HTML, DOM, Fetch, URL, Streams | [Specifications](https://spec.whatwg.org/), [GitHub](https://github.com/whatwg) |
| [W3C](https://www.w3.org/) | Develops Web standards (Web Audio, Web Crypto, WebAuthn, WebGPU) | [Standards](https://www.w3.org/TR/), [Web Applications WG](https://www.w3.org/groups/wg/webapps/) |
| [WICG](https://wicg.io/) | Incubates proposals before formal standardization | [GitHub](https://github.com/WICG/), [Discourse](https://discourse.wicg.io/) |
| [IETF](https://www.ietf.org/) | Internet standards (WebSocket RFC 6455, WebTransport, QUIC) | [RFCs](https://www.rfc-editor.org/) |
| [Khronos Group](https://www.khronos.org/) | Open standards for parallel computing (WebGL, WebGPU) | [WebGL Spec](https://www.khronos.org/webgl/), [WebGPU Spec](https://www.w3.org/TR/webgpu/) |
| [FIDO Alliance](https://fidoalliance.org/) | Passwordless authentication standards (WebAuthn, CTAP) | [FIDO Specs](https://fidoalliance.org/specs/) |
| [Privacy Sandbox](https://privacysandbox.com/) | Replacing third-party cookies with privacy-preserving APIs | [Documentation](https://developer.chrome.com/docs/privacy-sandbox/) |
| [Web Platform Tests](https://web-platform-tests.org/) | Shared cross-browser conformance test suite for all Web specifications | [GitHub](https://github.com/web-platform-tests/wpt), [Dashboard](https://wpt.fyi/) |
| [W3C Browser Specs](https://github.com/w3c/browser-specs) | Machine-readable curated list of Web specifications referenced by browsers | [Repository](https://github.com/w3c/browser-specs) |

### Documentation

| Resource | Description |
| -------- | ----------- |
| [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API) | Reference documentation for Web APIs, HTML, CSS, and JavaScript |
| [Web.dev](https://web.dev/) | Guides, case studies, and codelabs for modern web development |
| [Chrome for Developers](https://developer.chrome.com/) | Chromium release notes, API guides, and DevTools documentation |
| [Chrome Extension Docs](https://developer.chrome.com/docs/extensions/) | Documentation for the WebExtensions / Chrome Extension APIs |
| [WebKit Blog](https://webkit.org/blog/) | Feature announcements and status updates for Safari/WebKit |
| [Mozilla Hacks](https://hacks.mozilla.org/) | Articles about Firefox development and Web platform features |
| [Open Web Docs](https://openwebdocs.org/) | Independent organization contributing to Web documentation |
| [Microsoft Edge Docs](https://learn.microsoft.com/en-us/microsoft-edge/) | Documentation for Edge-specific features and APIs |

### Blogs & Newsletters

| Resource | Description |
| -------- | ----------- |
| [Chrome Developers Blog](https://developer.chrome.com/blog/) | Announcements for new Chromium features and Web APIs |
| [Web.dev Blog](https://web.dev/blog/) | Articles about accessibility, new APIs, and web platform features |
| [Bytes Newsletter](https://bytes.dev/) | Weekly JavaScript and Web API news digest |

### Communities & Forums

| Resource | Description |
| -------- | ----------- |
| [WICG Discourse](https://discourse.wicg.io/) | Discussion forum for incubating Web API proposals |
| [WHATWG GitHub](https://github.com/whatwg) | Repositories for WHATWG living standards (HTML, DOM, Fetch, URL) |
| [W3C GitHub](https://github.com/w3c) | Repositories for W3C specifications and working group notes |
| [Web Platform Tests GitHub](https://github.com/web-platform-tests/wpt) | Shared test suite where browser vendors and community contribute |
| [Open UI Community](https://open-ui.org/) | Community group working on standardizing HTML UI elements |
| [WebDX Community Group](https://www.w3.org/community/webdx/) | W3C community group for web platform DX and developer experience |

---

## Contributing

Contributions are welcome. When adding an API to this list, include:

1. **Name** — the commonly used name of the API
2. **Link** — URL to MDN documentation
3. **Spec** — standardization body and maturity (W3C REC, W3C WD, WHATWG Living, WICG CG, IETF RFC, Khronos, etc.)
4. **Support** — approximate browser engine support (Chromium version, Gecko version, WebKit version)
5. **Key Interfaces** — the main interfaces exposed to JavaScript
6. **Description** — a factual, implementation-neutral summary of what the API does

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this work.
