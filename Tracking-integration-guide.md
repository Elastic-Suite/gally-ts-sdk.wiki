# Tracking — JavaScript Snippet Integration

This guide explains how to integrate the Gally tracker on any page using an **asynchronous JavaScript snippet**, without a bundler or npm.

This approach is similar to Google Analytics or Matomo: a small inline stub is pasted in `<head>` and the full SDK loads asynchronously in the background. Events pushed before the SDK finishes loading are queued in `localStorage` and automatically replayed once the SDK is ready.

---

## How It Works

```
<head> parses
│
├── Inline stub runs synchronously
│   └── window.gallyEvent = { push: writeToLocalStorage }
│
├── SDK script tag injected → starts downloading (non-blocking)
│
<body> renders — page is fully interactive
│
├── Code pushes events anytime
│   └── gallyEvent.push({...}) → localStorage queue
│
SDK finishes downloading
│
└── onload → window.gallyEvent.init({ baseUri })
    └── TrackingEventManager.replayPersistedEvents()
        └── Sends all queued events to the API  ✅
```

No events are lost, even if they are triggered during the very first paint before the SDK has had time to download.

---

## Snippet

Paste this in the `<head>` of every page, **before any other script**. Only `sdkUrl` and `baseUri` need to be changed.

```html
<script>
  const gallyOptions = {
    sdkUrl: 'https://cdn.jsdelivr.net/npm/@gally/sdk/dist/browser/iife/gally-sdk.global.js',
    baseUri: 'https://your-gally-instance.com/api',
    uidCookieMaxAge: 60 * 60,
    vidCookieMaxAge: 365 * 24 * 60 * 60
  }
  ;(function(w,d,o){
    if(w.gallyEvent)return
    w.gallyEvent={push:function(i){try{const r=localStorage.getItem('gally-event-queue'),c=r?JSON.parse(r):[];c.push(i);localStorage.setItem('gally-event-queue',JSON.stringify(c))}catch(_){}}}
    const g=d.createElement('script'),s=d.scripts[0];g.async=1;g.src=o.sdkUrl;g.onload=function(){w.gallyEvent.init(o)};s.parentNode.insertBefore(g,s)
  })(window,document,gallyOptions)
</script>
```

### Configuration

| Constant | Description | Required | Default |
|---|---|---|---|
| `sdkUrl` | URL of the IIFE bundle, use either:<br />- **CDN URL:** https://cdn.jsdelivr.net/npm/@gally/sdk/dist/browser/iife/gally-sdk.global.js<br />- **Self-hosted:** [Self-hosting the sdk bundle](#self-hosting-the-sdk-bundle) | yes | |
| `baseUri` | Base URL of your Gally API instance | yes | |
| `uidCookieMaxAge` | Duration of the session cookie (to identify a navigation session) in seconds | no | 60 * 60 (1 hour) |
| `vidCookieMaxAge` | Duration of the visitor cookie (to identify a visitor on the long term) | no | 365 * 24 * 60 * 60 (1 year) |
---

## Pushing Events

Call `window.gallyEvent.push()` anywhere on the page, at any time — before or after the SDK loads.

### View event

```html
<script>
  window.gallyEvent.push({
    eventType: 'view',
    metadataCode: 'category',
    localizedCatalogCode: 'en_US',
    entityCode: 'cat_shoes',
  })
</script>
```


## Self-Hosting the SDK Bundle

Instead of relying on a CDN, you can serve the IIFE bundle from your own infrastructure.

**Build it:**

```bash
npm run build
# outputs dist/browser/iife/gally-sdk.global.js
```

**Serve it** and update `sdkUrl` to point to your server:

```js
const gallyOptions = {
  sdkUrl: 'https://assets.your-domain.com/gally-sdk.global.js',
  ...other options
}
```

---

## Using with a Bundler (React, Vue, etc.)

If your project already uses a bundler (Vite, Webpack, etc.), the snippet approach is **not recommended** — the SDK is already included in your bundle. Use `TrackingEventManager.init()` directly instead:

```ts
import { TrackingEventManager } from '@gally/sdk/browser'

const tracker = TrackingEventManager.init({
  baseUri: 'https://your-gally-instance.com/api',
})
```

> Ensure `TrackingEventManager.init()` is called at the start of your application before any usage of `push` or they will fail.

You can then push events as you would using IIFE
```
await tracker.push({
  eventType: TrackingEventType.VIEW,
  metadataCode: 'product',
  localizedCatalogCode: 'en_US',
  entityCode: 'SKU-001',
})
```

> Loading both the npm bundle and the IIFE bundle on the same page creates **two separate module instances** that conflict over `window.gallyEvent`. Use one or the other.

---

## Related

- [Tracking Events Guide](tracking-events) — full API reference for `TrackingEventManager`
- [Configuration Guide](configuration) — all configuration options
