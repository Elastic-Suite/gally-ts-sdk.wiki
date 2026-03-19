# Index Operations Guide

## Overview

The `IndexOperation` service manages the complete lifecycle of search indexes in Gally: creation, bulk indexing, installation, and management.

## Quick Start

```typescript
import { IndexOperation, Metadata } from '@gally/sdk'

const indexOp = new IndexOperation(config)
const metadata = new Metadata('product')
```

## Index Lifecycle

A typical index workflow:

1. **Create** - Create a new index
2. **Bulk** - Index documents into the new index
3. **Install** - Make the index live (atomic swap)
4. **Cleanup** - Remove old indexes (optional)

## Creating an Index

```typescript
const index = await indexOp.createIndex(metadata, localizedCatalogFr)

console.log(`Index created: ${index.name}`)
// Example: gally_localized_catalog_my_shop_fr_product_20240319_143052
```

### Index Naming Convention

Indexes are automatically named with a timestamp:
```
gally_localized_catalog_{catalog_code}_{metadata}_{timestamp}
```

This allows multiple indexes to coexist during deployment.

## Bulk Indexing Documents

### Basic Bulk Operation

```typescript
const documents = [
  {
    id: '1',
    sku: 'PROD-001',
    name: 'Product 1',
    price: [{ price: 29.99, group_id: 0 }],
    stock: { status: true, qty: 100 },
  },
  {
    id: '2',
    sku: 'PROD-002',
    name: 'Product 2',
    price: [{ price: 49.99, group_id: 0 }],
    stock: { status: true, qty: 50 },
  },
]

await indexOp.executeBulk(index, documents)
```

### Large Dataset Indexing

For large datasets, index in batches:

```typescript
const batchSize = 1000
const totalProducts = 50000

for (let offset = 0; offset < totalProducts; offset += batchSize) {
  const batch = await fetchProductsBatch(offset, batchSize)
  await indexOp.executeBulk(index, batch)
  
  console.log(`Indexed ${offset + batch.length}/${totalProducts} products`)
}
```

### Document Structure

Documents must match your source field definitions:

```typescript
interface ProductDocument {
  id: string                    // Required: unique identifier
  sku: string                   // reference field
  name: string                  // text field
  description?: string          // optional text field
  price: Array<{                // price field
    price: number
    group_id: number
  }>
  stock: {                      // stock field
    status: boolean
    qty?: number
  }
  brand?: string                // select field
  categories?: string[]         // category field (array of category IDs)
  image?: string                // image field
  // ... other fields
}
```

## Installing an Index

Make an index live (replaces the current live index atomically):

```typescript
const installedIndex = await indexOp.installIndex(index)

console.log(`Index installed: ${installedIndex.name}`)
```

### Zero-Downtime Deployment

The install operation is atomic:
1. New index is fully prepared
2. Atomic swap to new index
3. Old index remains available for rollback
4. No search downtime

## Complete Indexing Example

```typescript
import { IndexOperation, Metadata } from '@gally/sdk'

async function reindexCatalog(localizedCatalog, products) {
  const indexOp = new IndexOperation(config)
  const metadata = new Metadata('product')
  
  try {
    // 1. Create new index
    console.log('Creating index...')
    const index = await indexOp.createIndex(metadata, localizedCatalog)
    
    // 2. Index documents in batches
    console.log(`Indexing ${products.length} products...`)
    const batchSize = 1000
    
    for (let i = 0; i < products.length; i += batchSize) {
      const batch = products.slice(i, i + batchSize)
      await indexOp.executeBulk(index, batch)
      console.log(`Progress: ${Math.min(i + batchSize, products.length)}/${products.length}`)
    }
    
    // 3. Install index (make it live)
    console.log('Installing index...')
    await indexOp.installIndex(index)
    
    console.log('✓ Reindex completed successfully')
    
    return index
  } catch (error) {
    console.error('Reindex failed:', error.message)
    throw error
  }
}

// Usage
await reindexCatalog(localizedCatalogFr, products)
```

## Index Management

### Retrieving Live Index

```typescript
const liveIndex = await indexOp.getIndexByName(
  'gally_localized_catalog_my_shop_fr_product'
)

console.log(`Current live index: ${liveIndex.name}`)
```

### Listing Indexes

```typescript
// Get all indexes for a catalog/metadata
const indexes = await indexOp.listIndexes(metadata, localizedCatalogFr)

for (const index of indexes) {
  console.log(`- ${index.name} (${index.isInstalled ? 'LIVE' : 'inactive'})`)
}
```

## Category Indexing

Categories have their own metadata and indexes:

```typescript
const categoryMetadata = new Metadata('category')

// Create category index
const categoryIndex = await indexOp.createIndex(categoryMetadata, localizedCatalogFr)

// Index categories
const categories = [
  {
    id: '1',
    code: 'cat_shoes',
    name: 'Chaussures',
    position: 1,
  },
  {
    id: '2',
    code: 'cat_clothing',
    name: 'Vêtements',
    position: 2,
  },
]

await indexOp.executeBulk(categoryIndex, categories)
await indexOp.installIndex(categoryIndex)
```

## Price Groups

Prices support customer group segmentation:

```typescript
const product = {
  id: '1',
  sku: 'PROD-001',
  name: 'Product 1',
  price: [
    { price: 99.99, group_id: 0 },   // Default price
    { price: 89.99, group_id: 1 },   // VIP customers
    { price: 79.99, group_id: 2 },   // Wholesale customers
  ],
}
```

## Stock Management

Stock fields support status and quantity:

```typescript
// In stock
const inStockProduct = {
  id: '1',
  sku: 'PROD-001',
  stock: {
    status: true,
    qty: 100,
  },
}

// Out of stock
const outOfStockProduct = {
  id: '2',
  sku: 'PROD-002',
  stock: {
    status: false,
    qty: 0,
  },
}
```

## Error Handling

```typescript
try {
  const index = await indexOp.createIndex(metadata, localizedCatalog)
  await indexOp.executeBulk(index, documents)
  await indexOp.installIndex(index)
} catch (error) {
  if (error.response?.status === 400) {
    console.error('Invalid document structure:', error.message)
  } else if (error.response?.status === 404) {
    console.error('Catalog or metadata not found')
  } else {
    console.error('Indexing failed:', error.message)
  }
}
```

## Best Practices

1. **Index in batches** - Use batch sizes of 500-1000 documents for optimal performance
2. **Create before indexing** - Always create a new index before bulk operations
3. **Test before installing** - Verify index content before making it live
4. **Monitor progress** - Log progress for long-running operations
5. **Handle failures** - Implement retry logic for transient failures
6. **Keep old indexes** - Keep at least one previous index for rollback capability
7. **Use consistent IDs** - Ensure document IDs are stable across reindexes

## Performance Tips

### Parallel Indexing

For very large catalogs, index multiple batches in parallel:

```typescript
async function parallelIndex(index, documents, concurrency = 3) {
  const batchSize = 1000
  const batches = []
  
  for (let i = 0; i < documents.length; i += batchSize) {
    batches.push(documents.slice(i, i + batchSize))
  }
  
  // Process batches with concurrency limit
  for (let i = 0; i < batches.length; i += concurrency) {
    const chunk = batches.slice(i, i + concurrency)
    await Promise.all(chunk.map(batch => indexOp.executeBulk(index, batch)))
    console.log(`Progress: ${Math.min(i + concurrency, batches.length)}/${batches.length} batches`)
  }
}
```

### Incremental Updates

For small updates, create a new index only when necessary:

```typescript
// For daily full reindex
const shouldReindex = await checkIfReindexNeeded()

if (shouldReindex) {
  await reindexCatalog(localizedCatalog, products)
} else {
  console.log('Skipping reindex - no changes detected')
}
```

## Next Steps

- [Search Guide](Search) - Query your indexed data
- [Catalog Synchronization](Catalog-Synchronization) - Define data structure
- [Configuration](Configuration) - Configure the SDK

## See Also

- [Sample Data Fixtures](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/fixtures/sample-data.ts) - Complete examples
- [Integration Tests](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/integration/02-index-operations.test.ts) - Live test cases
