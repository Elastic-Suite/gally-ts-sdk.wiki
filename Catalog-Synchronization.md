# Catalog Synchronization Guide

## Overview

The `StructureSynchronizer` service manages catalog structure synchronization between your e-commerce platform and Gally. This includes catalogs, localized catalogs, metadata, source fields, and field options.

## Quick Start

```typescript
import {
  StructureSynchronizer,
  Catalog,
  LocalizedCatalog,
  Metadata,
  SourceField,
  Label,
} from '@gally/sdk'

const synchronizer = new StructureSynchronizer(config)
```

## Catalogs and Localized Catalogs

### Creating Catalogs

```typescript
// Create a catalog
const catalog = new Catalog('my_shop', 'My Shop')

// Create localized catalogs
const localizedCatalogFr = new LocalizedCatalog(
  catalog,
  'my_shop_fr',
  'My Shop FR',
  'fr_FR',
  'EUR',
)

const localizedCatalogEn = new LocalizedCatalog(
  catalog,
  'my_shop_en',
  'My Shop EN',
  'en_US',
  'USD',
)
```

### Synchronizing Catalogs

```typescript
// Sync all localized catalogs at once
await synchronizer.syncAllLocalizedCatalogs([
  localizedCatalogFr,
  localizedCatalogEn,
])

// Or sync a single localized catalog
await synchronizer.syncLocalizedCatalog(localizedCatalogFr)
```

## Source Fields

Source fields define the structure of your data (products, categories, etc.).

### Creating Source Fields

```typescript
const metadata = new Metadata('product')

// Text field
const nameField = new SourceField(
  metadata,
  'name',
  'text',
  'Product Name',
  [
    new Label(localizedCatalogFr, 'Nom du produit'),
    new Label(localizedCatalogEn, 'Product Name'),
  ]
)

// Price field
const priceField = new SourceField(
  metadata,
  'price',
  'price',
  'Price',
  [
    new Label(localizedCatalogFr, 'Prix'),
    new Label(localizedCatalogEn, 'Price'),
  ]
)

// Select field (enumeration)
const brandField = new SourceField(
  metadata,
  'brand',
  'select',
  'Brand',
  [
    new Label(localizedCatalogFr, 'Marque'),
    new Label(localizedCatalogEn, 'Brand'),
  ]
)
```

### Field Types

| Type        | Description                          | Example                 |
| ----------- | ------------------------------------ | ----------------------- |
| `text`      | Full-text searchable fields          | name, description       |
| `keyword`   | Non-analyzed exact-match fields      | SKU, reference          |
| `select`    | Enumerated values                    | brand, color            |
| `int`       | Integer numbers                      | stock quantity          |
| `boolean`   | True/false values                    | is_new, in_stock        |
| `float`     | Floating-point numbers               | weight, rating          |
| `price`     | Price with customer group support    | price                   |
| `stock`     | Stock status and quantity            | stock                   |
| `category`  | Category relationships               | categories              |
| `reference` | Unique identifiers                   | sku, ean                |
| `image`     | Image URLs                           | image, thumbnail        |
| `object`    | Complex nested objects               | custom data             |
| `date`      | Date/time fields                     | created_at, updated_at  |
| `location`  | Geographic coordinates               | store_location          |

### Synchronizing Source Fields

```typescript
await synchronizer.syncAllSourceFields([
  nameField,
  priceField,
  brandField,
  // ... more fields
])
```

## Source Field Options

For `select` type fields, you can define available options:

```typescript
import { SourceFieldOption, SourceFieldOptionLabel } from '@gally/sdk'

const brandOptions = [
  new SourceFieldOption(
    brandField,
    'nike',
    [
      new SourceFieldOptionLabel(localizedCatalogFr, 'Nike'),
      new SourceFieldOptionLabel(localizedCatalogEn, 'Nike'),
    ],
    1 // position
  ),
  new SourceFieldOption(
    brandField,
    'adidas',
    [
      new SourceFieldOptionLabel(localizedCatalogFr, 'Adidas'),
      new SourceFieldOptionLabel(localizedCatalogEn, 'Adidas'),
    ],
    2
  ),
]

await synchronizer.syncAllSourceFieldOptions(brandOptions)
```

## Complete Synchronization Example

```typescript
import {
  StructureSynchronizer,
  Catalog,
  LocalizedCatalog,
  Metadata,
  SourceField,
  SourceFieldOption,
  Label,
  SourceFieldOptionLabel,
} from '@gally/sdk'

const synchronizer = new StructureSynchronizer(config)

// 1. Create catalog structure
const catalog = new Catalog('my_shop', 'My Shop')
const localizedCatalogFr = new LocalizedCatalog(catalog, 'my_shop_fr', 'My Shop FR', 'fr_FR', 'EUR')
const localizedCatalogEn = new LocalizedCatalog(catalog, 'my_shop_en', 'My Shop EN', 'en_US', 'USD')

// 2. Sync catalogs
await synchronizer.syncAllLocalizedCatalogs([localizedCatalogFr, localizedCatalogEn])

// 3. Define source fields
const productMetadata = new Metadata('product')

const fields = [
  new SourceField(productMetadata, 'sku', 'reference', 'SKU', [
    new Label(localizedCatalogFr, 'Référence'),
    new Label(localizedCatalogEn, 'SKU'),
  ]),
  new SourceField(productMetadata, 'name', 'text', 'Name', [
    new Label(localizedCatalogFr, 'Nom'),
    new Label(localizedCatalogEn, 'Name'),
  ]),
  new SourceField(productMetadata, 'price', 'price', 'Price', [
    new Label(localizedCatalogFr, 'Prix'),
    new Label(localizedCatalogEn, 'Price'),
  ]),
  new SourceField(productMetadata, 'brand', 'select', 'Brand', [
    new Label(localizedCatalogFr, 'Marque'),
    new Label(localizedCatalogEn, 'Brand'),
  ]),
  new SourceField(productMetadata, 'stock', 'stock', 'Stock', [
    new Label(localizedCatalogFr, 'Stock'),
    new Label(localizedCatalogEn, 'Stock'),
  ]),
]

// 4. Sync source fields
await synchronizer.syncAllSourceFields(fields)

// 5. Sync options for select fields
const brandField = fields.find(f => f.code === 'brand')!
const brandOptions = [
  new SourceFieldOption(brandField, 'nike', [
    new SourceFieldOptionLabel(localizedCatalogFr, 'Nike'),
    new SourceFieldOptionLabel(localizedCatalogEn, 'Nike'),
  ], 1),
  new SourceFieldOption(brandField, 'adidas', [
    new SourceFieldOptionLabel(localizedCatalogFr, 'Adidas'),
    new SourceFieldOptionLabel(localizedCatalogEn, 'Adidas'),
  ], 2),
]

await synchronizer.syncAllSourceFieldOptions(brandOptions)

console.log('Catalog structure synchronized successfully!')
```

## Idempotency

All synchronization operations are idempotent - you can safely run them multiple times:

```typescript
// First run: creates catalogs and fields
await synchronizer.syncAllLocalizedCatalogs([localizedCatalogFr, localizedCatalogEn])
await synchronizer.syncAllSourceFields(fields)

// Second run: updates existing catalogs and fields (no duplicates)
await synchronizer.syncAllLocalizedCatalogs([localizedCatalogFr, localizedCatalogEn])
await synchronizer.syncAllSourceFields(fields)
```

## Error Handling

```typescript
try {
  await synchronizer.syncAllLocalizedCatalogs([localizedCatalogFr])
} catch (error) {
  if (error.response?.status === 401) {
    console.error('Authentication failed')
  } else if (error.response?.status === 400) {
    console.error('Invalid catalog data:', error.message)
  } else {
    console.error('Sync failed:', error.message)
  }
}
```

## Best Practices

1. **Sync structure before indexing** - Always sync catalog structure before creating indexes
2. **Use consistent codes** - Keep catalog and field codes consistent across environments
3. **Handle errors gracefully** - Implement retry logic for transient failures
4. **Batch operations** - Use `syncAll*` methods instead of syncing items individually
5. **Version control structure** - Store catalog structure in code for reproducibility

## Next Steps

- [Index Operations](Index-Operations) - Create and manage search indexes
- [Search Guide](Search) - Query your indexed data
- [Configuration](Configuration) - Configure the SDK

## See Also

- [Sample Data Fixtures](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/fixtures/sample-data.ts) - Complete examples
- [Integration Tests](https://github.com/Elastic-Suite/gally-ts-sdk/blob/main/tests/fixtures/integration/01-structure-sync.test.ts) - Live test cases
