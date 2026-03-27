# Tracking — JavaScript Snippet Integration

This guide explains how to integrate the Gally tracker on any page using an **asynchronous JavaScript snippet**, without a bundler or npm.

This approach is similar to Google Analytics or Matomo: a small inline stub is pasted in `<head>` and the full SDK loads asynchronously in the background. Events pushed before the SDK finishes loading are queued in `localStorage` and automatically replayed once the SDK is ready.

---

## How It Works

```
<head> parses
│
├── Inline stub runs synchronously
│   └── window.GallyEvent = { push: writeToLocalStorage }
│
├── SDK script tag injected → starts downloading (non-blocking)
│
<body> renders — page is fully interactive
│
├── Code pushes events anytime
│   └── GallyEvent.push({...}) → localStorage queue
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
  const BASE_URI    = 'https://your-gally-instance.com/api'
  const STORAGE_KEY = 'gally-event-queue'
  const SDK_URL     = 'https://cdn.jsdelivr.net/npm/@gally/sdk/dist/browser/iife/gally-sdk.global.js'
  ;(function(w,d,k,b,u){
    if(w.GallyEvent)return
    w.GallyEvent={push:function(i){try{const r=localStorage.getItem(k),c=r?JSON.parse(r):[];c.push(i);localStorage.setItem(k,JSON.stringify(c))}catch(_){}}}
    const g=d.createElement('script'),s=d.scripts[0];g.async=1;g.src=u;g.onload=function(){w.gallyEvent.init({baseUri:b})};s.parentNode.insertBefore(g,s)
  })(window,document,STORAGE_KEY,BASE_URI,SDK_URL)
</script>
```

### Configuration

| Constant | Description |
|---|---|
| `BASE_URI` | Base URL of your Gally API instance |
| `STORAGE_KEY` | localStorage key used to persist the event queue. Must match the value configured in `TrackingEventManager` (default: `gally-event-queue`) |
| `SDK_URL` | URL of the IIFE bundle. Use the CDN URL above or self-host `dist/browser/iife/gally-sdk.global.js` |

---

## Pushing Events

Call `window.GallyEvent.push()` anywhere on the page, at any time — before or after the SDK loads.

### View event

```html
<script>
  window.GallyEvent.push({
    eventType: 'view',
    metadataCode: 'category',
    localizedCatalogCode: 'en_US',
    entityCode: 'cat_shoes',
  })
</script>
```

### Search event

```html
<script>
  window.GallyEvent.push({
    eventType: 'search',
    metadataCode: 'product',
    localizedCatalogCode: 'en_US',
    payload: JSON.stringify({ query: 'running shoes' }),
  })
</script>
```

### Display event (product list impression)

```html
<script>
  window.GallyEvent.push({
    eventType: 'display',
    metadataCode: 'product',
    localizedCatalogCode: 'en_US',
    contextType: 'category',
    contextCode: 'cat_shoes',
    payload: JSON.stringify({
      items: [
        { entityCode: 'SKU-001', display: { position: 0 } },
        { entityCode: 'SKU-002', display: { position: 1 } },
      ],
    }),
  })
</script>
```

### Add to cart event

```html
<script>
  window.GallyEvent.push({
    eventType: 'add_to_cart',
    metadataCode: 'product',
    localizedCatalogCode: 'en_US',
    entityCode: 'SKU-001',
    payload: JSON.stringify({ cart: { qty: 1 } }),
  })
</script>
```

### Order event

```html
<script>
  window.GallyEvent.push({
    eventType: 'order',
    metadataCode: 'product',
    localizedCatalogCode: 'en_US',
    payload: JSON.stringify({
      order: { id: 'ORD-42', items: [{ sku: 'SKU-001', qty: 2 }] },
    }),
  })
</script>
```

---

## Event Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `eventType` | `string` | ✅ | One of `view`, `display`, `search`, `add_to_cart`, `order` |
| `metadataCode` | `string` | ✅ | The metadata entity type (e.g. `product`, `category`) |
| `localizedCatalogCode` | `string` | ✅ | Localized catalog code (e.g. `en_US`) |
| `entityCode` | `string` | | Identifier of the specific entity (e.g. product SKU, category code) |
| `contextType` | `string` | | Context type providing the event (e.g. `category`, `search`) |
| `contextCode` | `string` | | Context identifier matching `contextType` |
| `sourceEventType` | `string` | | Event type of the source context |
| `sourceMetadataCode` | `string` | | Metadata code of the source context |
| `payload` | `string` | | JSON-encoded additional data specific to the event type |
| `sessionUid` | `string` | | Session unique ID — auto-generated from cookie if omitted |
| `sessionVid` | `string` | | Visitor unique ID — auto-generated from cookie if omitted |

> **Note:** `sessionUid` and `sessionVid` are automatically populated by `TrackingEventManager` from cookies when events are replayed. You do not need to set them manually in the snippet.

---

## Self-Hosting the SDK Bundle

Instead of relying on a CDN, you can serve the IIFE bundle from your own infrastructure.

**Build it:**

```bash
npm run build
# outputs dist/browser/iife/gally-sdk.global.js
```

**Serve it** and update `SDK_URL` to point to your server:

```js
const SDK_URL = 'https://assets.your-domain.com/gally-sdk.global.js'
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

- [Tracking Events Guide](./Tracking-Events.md) — full API reference for `TrackingEventManager`
- [Configuration Guide](./Configuration.md) — all configuration options
