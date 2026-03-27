# Tracking Events Guide

## Overview

The Gally SDK provides comprehensive tracking capabilities to monitor user interactions throughout the shopping journey. This guide covers all event types and their required formats.

## Integration

For how to integrate the tracking SDK on a React or using JS:
[Integration guide](tracking-integration-guide)

## Event Types

### 1. View Events

Track page views (categories or products).

#### Category View
```typescript
await trackingManager.pushViewEvent({
  metadataCode: 'category',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'cat_shoes',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
  payload: JSON.stringify({
    product_list: {
      item_count: 5,
      current_page: 1,
      page_count: 1,
      sort_order: 'position',
      sort_direction: 'asc',
      filters: [],
    },
  }),
})
```

#### Product View
```typescript
await trackingManager.pushViewEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
  sourceEventType: TrackingEventType.SEARCH,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
})
```

### 2. Display Events

Track when products are shown in lists (category pages, search results).

```typescript
await trackingManager.pushDisplayEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sourceEventType: TrackingEventType.VIEW,
  sourceMetadataCode: 'category',
  contextType: 'category',
  contextCode: 'cat_shoes',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
  payload: JSON.stringify({
    items: [
      { entityCode: 'PROD-001', display: { position: 1 } },
      { entityCode: 'PROD-002', display: { position: 2 } },
      { entityCode: 'PROD-003', display: { position: 3 } },
    ],
  }),
})
```

### 3. Search Events

Track search queries with optional result metadata.

```typescript
await trackingManager.pushSearchEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
  payload: JSON.stringify({
    search_query: {
      is_spellchecked: false,
      query_text: 'shoes',
    },
    product_list: {
      item_count: 5,
      current_page: 1,
      page_count: 1,
      sort_order: 'relevance',
      sort_direction: 'desc',
      filters: [],
    },
  }),
})
```

### 4. Add to Cart Events

Track when products are added to the shopping cart.

```typescript
await trackingManager.pushAddToCartEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
  sourceEventType: TrackingEventType.VIEW,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
  payload: JSON.stringify({
    cart: { qty: 2 },
  }),
})
```

### 5. Order Events

Track completed orders with line items.

```typescript
await trackingManager.pushOrderEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sourceEventType: TrackingEventType.VIEW,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: 'user-session-id',
  sessionVid: 'visitor-id',
  payload: JSON.stringify({
    order: {
      order_id: 'ORD-12345',
      total: 309.97,
    },
    items: [
      { entityCode: 'PROD-001', order: { price: 129.99, qty: 1, row_total: 129.99 } },
      { entityCode: 'PROD-002', order: { price: 179.99, qty: 1, row_total: 179.99 } },
    ],
  }),
})
```

## Common Fields

All tracking events require these common fields:

- **`metadataCode`**: Entity type (e.g., `'product'`, `'category'`)
- **`localizedCatalogCode`**: Catalog identifier (e.g., `'my_shop_fr'`)
- **`sessionUid`**: User session identifier (persistent across visits)
- **`sessionVid`**: Visitor identifier (unique per browser/device)

## Context Fields

For events that occur within a context (e.g., viewing a product from search results):

- **`sourceEventType`**: The event type that led to this action (e.g., `TrackingEventType.SEARCH`)
- **`sourceMetadataCode`**: The metadata code of the source (e.g., `'product'`)
- **`contextType`**: The type of context (e.g., `'search'`, `'category'`)
- **`contextCode`**: The context identifier (e.g., search query `'shoes'`, category code `'cat_shoes'`)

## Payload Format Reference

### product_list Format
```typescript
{
  item_count: number      // Total number of products
  current_page: number    // Current page (1-based)
  page_count: number      // Total number of pages
  sort_order: string      // Field used for sorting
  sort_direction: string  // 'asc' or 'desc'
  filters: any[]          // Array of applied filters
}
```

### search_query Format
```typescript
{
  is_spellchecked: boolean  // Whether spell correction was applied
  query_text: string        // The search query text
}
```

### items Format (Display Events)
```typescript
[
  {
    entityCode: string  // Product identifier
    display: {
      position: number  // Display position (1-based)
    }
  }
]
```

### cart Format
```typescript
{
  qty: number  // Quantity added to cart
}
```

### order Format
```typescript
{
  order: {
    order_id: string  // Order identifier
    total: number     // Total order amount
  },
  items: [
    {
      entityCode: string  // Product identifier
      order: {
        price: number     // Unit price
        qty: number       // Quantity ordered
        row_total: number // Line total (price × qty)
      }
    }
  ]
}
```

## Event Flow Example

A typical user journey might generate these events:

1. **Search** → User searches for "shoes"
2. **Display** → Search results show 5 products
3. **View** → User clicks on first product
4. **Add to Cart** → User adds 2 items to cart
5. **Order** → User completes purchase

```typescript
// 1. Search
await trackingManager.pushSearchEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sessionUid: session.uid,
  sessionVid: session.vid,
  payload: JSON.stringify({
    search_query: { is_spellchecked: false, query_text: 'shoes' },
    product_list: { item_count: 5, current_page: 1, page_count: 1, sort_order: 'relevance', sort_direction: 'desc', filters: [] },
  }),
})

// 2. Display (search results)
await trackingManager.pushDisplayEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sourceEventType: TrackingEventType.SEARCH,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: session.uid,
  sessionVid: session.vid,
  payload: JSON.stringify({
    items: [
      { entityCode: 'PROD-001', display: { position: 1 } },
      { entityCode: 'PROD-002', display: { position: 2 } },
    ],
  }),
})

// 3. View product
await trackingManager.pushViewEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
  sourceEventType: TrackingEventType.SEARCH,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: session.uid,
  sessionVid: session.vid,
})

// 4. Add to cart
await trackingManager.pushAddToCartEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  entityCode: 'PROD-001',
  sourceEventType: TrackingEventType.VIEW,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: session.uid,
  sessionVid: session.vid,
  payload: JSON.stringify({ cart: { qty: 2 } }),
})

// 5. Order
await trackingManager.pushOrderEvent({
  metadataCode: 'product',
  localizedCatalogCode: 'my_shop_fr',
  sourceEventType: TrackingEventType.VIEW,
  sourceMetadataCode: 'product',
  contextType: 'search',
  contextCode: 'shoes',
  sessionUid: session.uid,
  sessionVid: session.vid,
  payload: JSON.stringify({
    order: { order_id: 'ORD-12345', total: 259.98 },
    items: [{ entityCode: 'PROD-001', order: { price: 129.99, qty: 2, row_total: 259.98 } }],
  }),
})
```

## Validation

The SDK automatically validates all tracking events before sending them to the API. Validation includes:

- ✅ Required fields presence
- ✅ Payload structure and types
- ✅ Nested object formats
- ✅ Array content validation

If validation fails, the SDK will throw a descriptive error:

```typescript
try {
  await trackingManager.pushViewEvent({ /* invalid data */ })
} catch (error) {
  console.error(error.message)
  // Example: "entityCode is required for view event"
  // Example: "payload.items must be of type non-empty-array for display event"
}
```

## Performance Optimization

The TrackingEventManager includes built-in optimizations:

- **Batching**: Multiple events sent in single request (default: 10 events)
- **Debouncing**: Delays requests to allow batching (default: 300ms)
- **Throttling**: Rate limiting to prevent API overload (default: 1000ms)

Configure these settings when creating the manager:

```typescript
const trackingManager = new TrackingEventManager(config, {
  batchSize: 20,      // Increase batch size
  debounceMs: 500,    // Wait longer before flushing
  throttleMs: 2000,   // Minimum time between requests
})
```

## Best Practices

1. **Always include context**: Provide `sourceEventType`, `contextType`, and `contextCode` when available
2. **Track display events**: Important for measuring product visibility and click-through rates
3. **Flush on navigation**: Call `trackingManager.flushPending()` before page unload
4. **Use consistent session IDs**: Maintain the same `sessionUid` and `sessionVid` throughout the session
5. **Validate payloads**: Ensure all required fields are present before calling push methods

## See Also

- [Sample Tracking Events](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/fixtures/sample-tracking-events.ts) - Complete examples
- [Integration Tests](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/tests/integration/05-tracking-events.test.ts) - Live test cases
- [Validator Documentation](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/src/validators/TrackingEventValidator.ts) - Validation rules
