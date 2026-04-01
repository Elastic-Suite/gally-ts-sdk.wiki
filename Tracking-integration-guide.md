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

Paste this in the `<head>` of every page, **before any other script**. Only the three constants at the top need to be changed.

```html
<script>
  const GALLY_BASE_URI    = 'https://your-gally-instance.com/api'
  const GALLY_STORAGE_KEY = 'gally-event-queue'
  const GALLY_SDK_URL     = 'https://cdn.jsdelivr.net/npm/@gally/sdk/dist/browser/iife/gally-sdk.global.js'
  ;(function(w,d,k,b,u){
    if(w.gallyEvent)return
    w.GallyEvent={push:function(i){try{const r=localStorage.getItem(k),c=r?JSON.parse(r):[];c.push(i);localStorage.setItem(k,JSON.stringify(c))}catch(_){}}}
    const g=d.createElement('script'),s=d.scripts[0];g.async=1;g.src=u;g.onload=function(){w.gallyEvent.init({baseUri:b})};s.parentNode.insertBefore(g,s)
  })(window,document,GALLY_STORAGE_KEY,GALLY_BASE_URI,GALLY_SDK_URL)
</script>
```

### Configuration

| Constant | Description |
|---|---|
| `GALLY_BASE_URI` | Base URL of your Gally API instance |
| `GALLY_STORAGE_KEY` | localStorage key used to persist the event queue. Must match the value configured in `TrackingEventManager` (default: `gally-event-queue`) |
| `GALLY_SDK_URL` | URL of the IIFE bundle. Use the CDN URL above or self-host `dist/browser/iife/gally-sdk.global.js` |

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

**Serve it** and update `GALLY_SDK_URL` to point to your server:

```js
const GALLY_SDK_URL = 'https://assets.your-domain.com/gally-sdk.global.js'
```

---

## Using with a Bundler (React, Vue, etc.)

If your project already uses a bundler (Vite, Webpack, etc.), the snippet approach is **not recommended** — the SDK is already included in your bundle. Use `TrackingEventManager.init()` directly instead:

```ts
import { TrackingEventManager } from '@gally/sdk/browser'

const tracker = TrackingEventManager.init({
  baseUri: 'https://your-gally-instance.com/api',
})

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
