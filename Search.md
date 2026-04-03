# Search Guide

## Overview

The `SearchManager` service provides powerful search capabilities including full-text search, filtering, faceting, sorting, and pagination.

## Quick Start

```typescript
import { SearchManager, Request, Metadata } from '@gally/sdk'

const searchManager = new SearchManager(config)

const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  searchQuery: 'shoes',
  currentPage: 1,
  pageSize: 10,
})

const response = await searchManager.search(request)
```

## Basic Search

### Text Search

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  searchQuery: 'nike shoes',
  currentPage: 1,
  pageSize: 20,
})

const response = await searchManager.search(request)

console.log(`Found ${response.getTotalCount()} products`)

for (const product of response.getCollection()) {
  console.log(`- ${product.name} (${product.sku})`)
}
```

### Browse All Products

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  searchQuery: '', // Empty query = browse all
  currentPage: 1,
  pageSize: 50,
})

const response = await searchManager.search(request)
```

## Field Selection

Choose which fields to return:

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  selectedFields: ['id', 'sku', 'name', 'price', 'stock'],
  searchQuery: 'shoes',
})

const response = await searchManager.search(request)

for (const product of response.getCollection()) {
  console.log({
    id: product.id,
    sku: product.sku,
    name: product.name,
    price: product.price,
    stock: product.stock,
  })
}
```

## Pagination

### Basic Pagination

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  currentPage: 2,
  pageSize: 20,
})

const response = await searchManager.search(request)

console.log(`Page ${response.currentPage} of ${response.pageCount}`)
console.log(`Showing ${response.collection.length} of ${response.getTotalCount()} total`)
```

### Iterate Through Pages

```typescript
async function getAllProducts(searchManager, localizedCatalog) {
  const allProducts = []
  let currentPage = 1
  let hasMore = true
  
  while (hasMore) {
    const request = new Request({
      localizedCatalog,
      metadata: new Metadata('product'),
      currentPage,
      pageSize: 100,
    })
    
    const response = await searchManager.search(request)
    allProducts.push(...response.getCollection())
    
    hasMore = currentPage < response.pageCount
    currentPage++
  }
  
  return allProducts
}
```

## Filtering

### Single Filter

```typescript
import { Filter } from '@gally/sdk'

const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  filters: [
    {
      brand__value: {
        eq: 'nike'
      }
    }
  ]
})
```

### Multiple Filters

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  filters: [
    {
      brand__value: {
        eq: 'nike'
      },
    },
    {
      color__value: {
        in: ['blue', 'white']
      }
    },
    {
      price__price: {
        gte: 100,
        lte: 200
      }
    }
  ],
})
```

More information about filters are available on the [Gally wiki](https://github.com/Elastic-Suite/gally/wiki/)

## Sorting

### Get Available Sort Options

```typescript
const sortOptions = await searchManager.getProductSortingOptions()

for (const option of sortOptions) {
  console.log(`- ${option.code}: ${option.label}`)
}

// Example output:
// - _score: Relevance
// - name: Name
// - price__price: Price
// - stock__status: Stock status
// - category__position: Position
```

### Apply Sorting

```typescript

const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  sortField: 'price__price',
  sortDirection: 'asc'
})

// Sort by relevance (default for searches)
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  searchQuery: 'shoes',
  sortField: '_score',
  sortDirection: 'desc',
})
```

## Aggregations (Facets)

### Get Aggregations

```typescript
const response = await searchManager.search(request)

const aggregations = response.getAggregations()

for (const agg of aggregations) {
  console.log(`${agg.label} (${agg.type}):`)
  
  for (const option of agg.options) {
    console.log(`  - ${option.label}: ${option.count} products`)
  }
}

// Example output:
// Brand (checkbox):
//   - Nike: 42 products
//   - Adidas: 38 products
// Price (slider):
//   - 0-50: 25 products
//   - 50-100: 30 products
```

### Facet Types

| Type       | Description                    | Example               |
| ---------- | ------------------------------ | --------------------- |
| `checkbox` | Multiple selection facets      | Brand, Color          |
| `boolean`  | Yes/No facets                  | In Stock, On Sale     |
| `slider`   | Range facets                   | Price, Rating         |
| `category` | Hierarchical category facets   | Category Tree         |

## Autocomplete

### Autocomplete Search

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  searchQuery: 'sho',
  isAutocomplete: true,
  pageSize: 5,
})

const response = await searchManager.search(request)

for (const suggestion of response.getCollection()) {
  console.log(`- ${suggestion.name}`)
}
```

## Complete Search Example

```typescript
import {
  SearchManager,
  Request,
  Filter,
  Metadata,
} from '@gally/sdk'

async function searchProducts({
  query = '',
  page = 1,
  pageSize = 20,
  brand = [],
  inStock = null,
  priceRange = null,
  sortBy = '_score',
  sortOrder = 'desc',
}) {
  const searchManager = new SearchManager(config)
  
  // Build filters
  const filters = []
  
  if (brand.length > 0) {
    filters.push({
      brand: { in: brand } 
    })
  }
  
  if (inStock !== null) {
    filters.push({
      stock__status: { eq: inStock } 
    })
  }
  
  if (priceRange) {
    const [minPrice, maxPrice] = priceRange.split('-') 
    filters.push({
      price__price: { gte: minPrice, lte: maxPrice } 
    })
  }
  
  // Create request
  const request = new Request({
    localizedCatalog: localizedCatalogFr,
    metadata: new Metadata('product'),
    searchQuery: query,
    currentPage: page,
    pageSize,
    filters,
    sortField: sortBy,
    sortDirection: sortOrder,
    selectedFields: ['id', 'sku', 'name', 'price', 'stock', 'brand', 'image'],
  })
  
  // Execute search
  const response = await searchManager.search(request)
  
  return {
    products: response.getCollection(),
    total: response.getTotalCount(),
    currentPage: response.currentPage,
    pageCount: response.pageCount,
    aggregations: response.getAggregations(),
  }
}

// Usage
const results = await searchProducts({
  query: 'running shoes',
  page: 1,
  pageSize: 20,
  brand: ['nike', 'adidas'],
  inStock: true,
  priceRange: '50-150',
  sortBy: 'price__price',
  sortOrder: 'asc',
})

console.log(`Found ${results.total} products`)
console.log(`Page ${results.currentPage} of ${results.pageCount}`)

for (const product of results.products) {
  console.log(`- ${product.name}: €${product.price[0].price}`)
}
```

## Browser Usage

For client-side search (recommended for frontend apps):

```typescript
import { SearchManager, Configuration } from '@gally/sdk/browser'

const config = new Configuration({
  baseUri: 'https://your-gally-instance.com/api/',
})

const searchManager = new SearchManager(config)

// Use exactly as shown above
const response = await searchManager.search(request)
```

## Advanced Features

### Category Context

Search within a specific category:

```typescript
const request = new Request({
  localizedCatalog: localizedCatalogFr,
  metadata: new Metadata('product'),
  categoryCode: 'cat_shoes',
  searchQuery: 'nike',
})
```

### Boost Fields

Custom boosting is configured server-side via Gally's admin interface. The SDK automatically applies configured boost values.

### Spell Correction

Spell correction is applied automatically by Gally when enabled.

## Performance Tips

1. **Limit selected fields** - Only request fields you need
2. **Use appropriate page sizes** - 20-50 items is optimal
3. **Cache search results** - Cache results on the client side
4. **Debounce autocomplete** - Wait for user to finish typing
5. **Use browser export** - Smaller bundle size for frontend

## Error Handling

```typescript
try {
  const response = await searchManager.search(request)
} catch (error) {
  if (error.response?.status === 404) {
    console.error('Catalog or index not found')
  } else if (error.response?.status === 400) {
    console.error('Invalid search request:', error.message)
  } else {
    console.error('Search failed:', error.message)
  }
}
```

## Next Steps

- [Tracking Events](Tracking-Events) - Track user interactions
- [Index Operations](Index-Operations) - Manage search indexes
- [Catalog Synchronization](Catalog-Synchronization) - Define data structure

## See Also

- [Sample Data Fixtures](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/fixtures/sample-data.ts) - Complete examples
- [Integration Tests](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/integration/03-search.test.ts) - Live test cases
- [Gally wiki](https://github.com/Elastic-Suite/gally/wiki/) - Full Gally documentation
