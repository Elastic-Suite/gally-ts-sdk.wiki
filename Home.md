# Gally SDK Documentation

Complete documentation for the Gally TypeScript SDK.

## Getting Started

- **[Main README](https://github.com/Elastic-Suite/gally-ts-sdk/blob/master/README.md)** - Quick start and overview
- **[Configuration](Configuration)** - Setup and configuration guide

## Core Features

### Catalog Management
- **[Catalog Synchronization](Catalog-Synchronization)** - Complete guide to syncing catalogs, metadata, source fields, and field options

### Indexing & Search
- **[Index Operations](Index-Operations)** - Creating, bulk indexing, and managing search indexes
- **[Search](Search)** - Full-text search, filtering, faceting, sorting, and pagination

### Analytics
- **[Tracking Events](Tracking-Events)** - Track user interactions (views, searches, add-to-cart, orders)

## Quick Links by Use Case

### E-commerce Implementation
1. [Configure SDK](Configuration)
2. [Sync catalog structure](Configuration)
3. [Index products](Index-Operations)
4. [Implement search](Search)
5. [Track user behavior](Tracking-Events)

### Frontend Integration (Search Only)
1. [Configure SDK](Configuration)
2. [Implement search](Search)
3. [Track events](Tracking-Events)

### Backend Integration (Full SDK)
1. [Configure SDK](Configuration)
2. [Sync catalogs](Catalog-Synchronization)
3. [Manage indexes](Index-Operations)
4. [Search API](Search)

## Code Examples

All documentation includes complete, working code examples. Additional examples can be found in:

- **[Sample Data](https://github.com/Elastic-Suite/gally-ts-sdk/blob/master/tests/fixtures/sample-data.ts)** - Catalog and product fixtures
- **[Sample Tracking Events](https://github.com/Elastic-Suite/gally-ts-sdk/blob/master/tests/fixtures/sample-tracking-events.ts)** - Event tracking fixtures
- **[Integration Tests](https://github.com/Elastic-Suite/gally-ts-sdk/blob/master/tests/integration/)** - Live test cases against real Gally instance

## API Reference

### Main Services

| Service | Description | Documentation                                 |
|---------|-------------|-----------------------------------------------|
| `Configuration` | SDK configuration | [Configuration Guide](Configuration)          |
| `StructureSynchronizer` | Catalog structure sync | [Catalog Sync Guide](Catalog-Synchronization) |
| `IndexOperation` | Index management | [Index Operations Guide](Index-Operations)    |
| `SearchManager` | Search queries | [Search Guide](Search)                        |
| `TrackingEventManager` | Event tracking | [Tracking Events Guide](Tracking-Events)      |

### Core Entities

- `Catalog` - Catalog definition
- `LocalizedCatalog` - Localized catalog (language/currency)
- `Metadata` - Entity type (product, category, etc.)
- `SourceField` - Field definition
- `SourceFieldOption` - Field option for select fields
- `Request` - Search request
- `Response` - Search response
- `Filter` - Search filter
- `SortingOption` - Sort option

## Browser vs Node.js

### Browser Bundle
```typescript
import { SearchManager, Configuration } from '@gally/sdk/browser'

// No credentials needed - search and tracking are public APIs
const config = new Configuration({
  baseUri: 'https://your-gally-instance.com/api/',
})
```
**Includes:** SearchManager, TrackingEventManager, Request, Response, and related entities  
**Size:** Smaller bundle optimized for frontend  
**Note:** No authentication required - search and tracking APIs are public

### Node.js Full SDK
```typescript
import { StructureSynchronizer, IndexOperation } from '@gally/sdk'
```
**Includes:** All features including catalog sync and indexing  
**Use for:** Backend services, CI/CD pipelines, data synchronization

## Need Help?

- 📖 Read the guides above
- 🐛 [Report bugs](https://github.com/Elastic-Suite/gally-ts-sdk/issues)
- 💬 [Ask questions](https://github.com/Elastic-Suite/gally-ts-sdk/discussions)
- 🔍 Search existing issues and discussions

## Contributing

See the main [README](https://github.com/Elastic-Suite/gally-ts-sdk/blob/master/README.md) for contribution guidelines.
