# Tracking Events Guide

## Overview

The Gally SDK tracks user interactions throughout the shopping journey via a single `push()` method. Two key features keep event calls minimal:

- **Automatic session management** — `sessionUid` (session cookie) and `sessionVid` (long-term cookie) are generated and persisted automatically. You never need to pass them.
- **Automatic context inference** — after a category view or search event, the SDK stores the context in `sessionStorage` and silently applies it to all subsequent events. You only declare the context once.

For how to integrate the tracker on your page, see the [Integration Guide](tracking-integration-guide).

---

## Initialization

```typescript
import { TrackingEventManager, TrackingEventType } from '@gally/sdk/browser'

const tracker = TrackingEventManager.init({
  baseUri: 'https://your-gally-instance.com/api',
})
```

`init()` is a singleton — calling it multiple times always returns the same instance. The tracker is also available globally as `window.gallyEvent` after the first call.

---

## Event Types

### 1. View — Category

Viewing a category page sets the context for all subsequent events in the session.

```typescript
await tracker.push({
  eventType: TrackingEventType.VIEW,
  metadataCode: 'category',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'cat_shoes',
  payload: JSON.stringify({
    product_list: {
      item_count: 24,
      current_page: 1,
      page_count: 3,
      sort_order: 'position',
      sort_direction: 'asc',
      filters: [],
    },
  }),
})
```

> After this call, `contextType: 'category'` and `contextCode: 'cat_shoes'` are automatically applied to all following events.

---

### 2. Display

Track the list of products rendered on screen. Context is injected automatically.

```typescript
await tracker.push({
  eventType: TrackingEventType.DISPLAY,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  payload: JSON.stringify({
    items: [
      { entityCode: 'PROD-001', display: { position: 0 } },
      { entityCode: 'PROD-002', display: { position: 1 } },
      { entityCode: 'PROD-003', display: { position: 2 } },
    ],
  }),
})
```

---

### 3. View — Product

Context from the previous category view or search is applied automatically.

```typescript
await tracker.push({
  eventType: TrackingEventType.VIEW,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
})
```

---

### 4. Search

A search event sets the context for all subsequent events (`contextType: 'search'`, `contextCode: <query>`).

```typescript
await tracker.push({
  eventType: TrackingEventType.SEARCH,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  payload: JSON.stringify({
    search_query: {
      is_spellchecked: false,
      query_text: 'running shoes',
    },
    product_list: {
      item_count: 12,
      current_page: 1,
      page_count: 2,
      sort_order: 'relevance',
      sort_direction: 'desc',
      filters: [],
    },
  }),
})
```

---

### 5. Add to Cart

```typescript
await tracker.push({
  eventType: TrackingEventType.ADD_TO_CART,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
  payload: JSON.stringify({
    cart: { qty: 2 },
    child_sku: 'PROD-001-RED-XL'
  }),
})
```
> ⚠️ For **entityCode** use the **parent product SKU**, for **child_sku** prefer using the **child product SKU** if available 
---

### 6. Order

```typescript
await tracker.push({
  eventType: TrackingEventType.ORDER,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  payload: JSON.stringify({
    order: {
      order_id: 'ORD-12345',
      total: 259.98,
    },
    items: [
      {
        child_sku: 'PROD-001-RED-XL',
        entityCode: 'PROD-001',
        order: { price: 129.99, qty: 2, row_total: 259.98 }
      },
    ],
  }),
})
```
> ⚠️ For **entityCode** use the **parent product SKU**, for **child_sku** prefer using the **child product SKU** if available 
---

## Typical User Journey

Context propagates automatically across the session. You only set it once — on the first category view or search.

```typescript
// 1. User lands on the "Shoes" category
await tracker.push({
  eventType: TrackingEventType.VIEW,
  metadataCode: 'category',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'cat_shoes',         // → sets context: category / cat_shoes
})

// 2. Products are rendered
await tracker.push({
  eventType: TrackingEventType.DISPLAY,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  payload: JSON.stringify({        // context auto-applied ✅
    items: [
      { entityCode: 'PROD-001', display: { position: 0 } },
      { entityCode: 'PROD-002', display: { position: 1 } },
    ],
  }),
})

// 3. User clicks a product
await tracker.push({
  eventType: TrackingEventType.VIEW,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',          // context auto-applied ✅
})

// 4. User adds to cart
await tracker.push({
  eventType: TrackingEventType.ADD_TO_CART,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',          // context auto-applied ✅
  payload: JSON.stringify({ 
    child_sku: 'PROD-001-RED-XL',
    cart: { qty: 1 } 
  }),
})

// 5. User checks out
await tracker.push({
  eventType: TrackingEventType.ORDER,
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  payload: JSON.stringify({        // context auto-applied ✅
    order: { order_id: 'ORD-42', total: 129.99 },
    items: [
      { 
        entityCode: 'PROD-001', 
        child_sku: 'PROD-001-RED-XL', 
        order: { price: 129.99, qty: 1, row_total: 129.99 } 
      }
    ],
  }),
})
```

---

## Context Inference Rules

| Event | Sets context |
|---|---|
| `VIEW` with `metadataCode: 'category'` | `contextType: 'category'`, `contextCode: entityCode` |
| `SEARCH` | `contextType: 'search'`, `contextCode: payload.search_query.query_text` |
| `VIEW` (product), `ORDER` | Updates `sourceEventType` / `sourceMetadataCode` only |
| `DISPLAY`, `ADD_TO_CART` | Does not update context |

Context is stored in `sessionStorage` and persists across page navigations within the same browser tab.

---

## Session Identifiers

| Cookie | Type | Lifetime | Description |
|---|---|---|---|
| `gally-session-uid` | Session cookie | 1 hour | Unique ID for the current browsing session |
| `gally-session-vid` | Persistent cookie | 1 year | Unique ID for the visitor across sessions |

Both are created on the first tracked event and never need to be passed manually.

---

## Event Fields Reference

| Field | Required | Description |
|---|---|---|
| `eventType` | ✅ | `TrackingEventType.VIEW / DISPLAY / SEARCH / ADD_TO_CART / ORDER` |
| `metadataCode` | ✅ | Entity type: `'product'` or `'category'` |
| `localizedCatalogCode` | ✅ | Catalog code, e.g. `'my_shop_fr'` |
| `entityCode` | Context-dependent | Product SKU or category code |
| `contextType` | Auto-inferred | `'category'` or `'search'` |
| `contextCode` | Auto-inferred | Category code or search query |
| `sourceEventType` | Auto-inferred | Event type that set the current context |
| `sourceMetadataCode` | Auto-inferred | Metadata code of the context-setting event |
| `sessionUid` | Auto-generated | Omit — populated from cookie automatically |
| `sessionVid` | Auto-generated | Omit — populated from cookie automatically |
| `payload` | Event-dependent | JSON-encoded event-specific data (see below) |

---

## Payload Formats by events

### VIEW (category) and SEARCH
```typescript
product_list: {
  item_count: number,
  current_page: number,
  page_count: number,
  sort_order: string,
  sort_direction: 'asc' | 'desc',
  filters: Array<{ name: string, value: string }>
}

// Only for SEARCH events
search_query: {
  is_spellchecked: boolean,
  query_text: string
}

```

### DISPLAY
```typescript
items: Array<{
  entityCode: string,
  display: { position: number }
}>
```

### ADD_TO_CART
```typescript
cart: {
  qty: number
}
child_sku: string
```

### ORDER
```typescript
order: {
  order_id: string,
  total: number
}
items: Array<{
  entityCode: string,
  child_sku: string,
  order: { price: number, qty: number, row_total: number }
}>
```

---

## Performance

| Setting | Default | Description |
|---|---|---|
| `batchSize` | `10` | Max events per API request |
| `debounceMs` | `300` | Delay before flushing the queue |
| `throttleMs` | `1000` | Minimum time between requests |

```typescript
const tracker = TrackingEventManager.init({
  baseUri: 'https://your-gally-instance.com/api',
  batchSize: 20,
  debounceMs: 500,
  throttleMs: 2000,
})
```

Call `tracker.flushPending()` before page unload to ensure no events are lost:

```typescript
window.addEventListener('beforeunload', () => tracker.flushPending())
```

---

## See Also

- [Integration Guide](tracking-integration-guide) — snippet and bundler setup
- [Configuration Guide](configuration) — all configuration options
