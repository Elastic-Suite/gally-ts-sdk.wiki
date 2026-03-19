# Configuration Guide

## Overview

The Gally SDK requires configuration to connect to your Gally instance. This guide covers all configuration options and best practices.

## Basic Configuration

```typescript
import { Configuration } from '@gally/sdk'

const config = new Configuration({
  baseUri: 'https://your-gally-instance.com/api/',
  user: 'admin@example.com',
  password: 'your-password',
  checkSSL: true,
})
```

## Configuration Options

| Option     | Type      | Required | Default | Description                                    |
| ---------- | --------- | -------- | ------- | ---------------------------------------------- |
| `baseUri`  | `string`  | ✅       | -       | Base URI of your Gally API (must end with `/`) |
| `user`     | `string`  | ⚠️       | -       | User email for authentication (not required for browser/public APIs) |
| `password` | `string`  | ⚠️       | -       | User password (not required for browser/public APIs) |
| `checkSSL` | `boolean` | ❌       | `true`  | Enable SSL certificate verification            |

**Note:** `user` and `password` are only required for **backend operations** (catalog sync, indexing). For **browser usage** (search and tracking), credentials are not needed as these are public APIs.

## Browser Configuration

For client-side applications, use the browser export and configure without credentials:

```typescript
import { SearchManager, TrackingEventManager, Configuration } from '@gally/sdk/browser'

// No credentials required for public APIs
const config = new Configuration({
  baseUri: 'https://your-gally-instance.com/api/',
  checkSSL: true,
})

// Use for search
const searchManager = new SearchManager(config)

// Use for tracking
const trackingManager = new TrackingEventManager(config)
```

### Why No Credentials?

Search and tracking are **public-facing APIs** designed to be called directly from the browser:
- ✅ **Search** - Users need to search your catalog
- ✅ **Tracking** - Track user behavior for analytics

Authentication is only required for **administrative operations**:
- ⚠️ **Catalog sync** - Modifying catalog structure
- ⚠️ **Indexing** - Managing search indexes

### Security Considerations

When using the SDK in the browser:
- ✅ **Use HTTPS** - Always use secure connections
- ✅ **Rate limiting** - Implement client-side rate limiting
- ✅ **CORS** - Ensure your Gally instance allows your domain
- ❌ **Never expose admin credentials** - Use the browser bundle only for search and tracking

## Environment-Specific Configuration

### Development

```typescript
const devConfig = new Configuration({
  baseUri: 'http://localhost:8000/api/',
  user: 'dev@example.com',
  password: 'dev-password',
  checkSSL: false, // Disable SSL check for local development
})
```

### Production

```typescript
const prodConfig = new Configuration({
  baseUri: 'https://gally.yourcompany.com/api/',
  user: process.env.GALLY_USER,
  password: process.env.GALLY_PASSWORD,
  checkSSL: true, // Always enable SSL check in production
})
```

## Environment Variables

Store sensitive configuration in environment variables:

```bash
# .env
GALLY_BASE_URI=https://your-gally-instance.com/api/
GALLY_USER=admin@example.com
GALLY_PASSWORD=your-secure-password
GALLY_CHECK_SSL=true
```

Load with dotenv:

```typescript
import 'dotenv/config'

const config = new Configuration({
  baseUri: process.env.GALLY_BASE_URI!,
  user: process.env.GALLY_USER!,
  password: process.env.GALLY_PASSWORD!,
  checkSSL: process.env.GALLY_CHECK_SSL === 'true',
})
```

## Token Cache Manager

Implement custom token caching to improve performance and reduce authentication requests:

```typescript
import { TokenCacheManager } from '@gally/sdk'

// Example: In-memory cache
const tokenCache: TokenCacheManager = {
  async getToken(getToken, useCache = true) {
    if (useCache) {
      const cached = await myCache.get('gally_token')
      if (cached) return cached
    }
    const token = await getToken()
    await myCache.set('gally_token', token)
    return token
  },
}

// Use with services
const indexOp = new IndexOperation(config, tokenCache)
const trackingManager = new TrackingEventManager(config, tokenCache)
```

### Redis Token Cache Example

```typescript
import Redis from 'ioredis'

const redis = new Redis()

const tokenCache: TokenCacheManager = {
  async getToken(getToken, useCache = true) {
    const cacheKey = 'gally:auth:token'
    
    if (useCache) {
      const cached = await redis.get(cacheKey)
      if (cached) {
        return JSON.parse(cached)
      }
    }
    
    const token = await getToken()
    
    // Cache for 1 hour (tokens typically expire after 1 hour)
    await redis.setex(cacheKey, 3600, JSON.stringify(token))
    
    return token
  },
}
```

## SSL Certificate Verification

### Production (Recommended)

Always enable SSL verification in production:

```typescript
const config = new Configuration({
  baseUri: 'https://gally.yourcompany.com/api/',
  user: process.env.GALLY_USER!,
  password: process.env.GALLY_PASSWORD!,
  checkSSL: true, // ✅ Verify SSL certificates
})
```

### Development (Self-Signed Certificates)

For development with self-signed certificates:

```typescript
const config = new Configuration({
  baseUri: 'https://localhost:8000/api/',
  user: 'dev@example.com',
  password: 'dev-password',
  checkSSL: false, // ⚠️ Only for development!
})
```

**⚠️ Warning**: Never disable SSL verification in production environments.

## Configuration Validation

The SDK validates configuration on initialization:

```typescript
try {
  const config = new Configuration({
    baseUri: 'invalid-url', // ❌ Missing protocol
    user: '',               // ❌ Empty user
    password: '',           // ❌ Empty password
  })
} catch (error) {
  console.error('Configuration error:', error.message)
}
```

## Best Practices

1. **Use environment variables** for sensitive data
2. **Enable SSL verification** in production
3. **Implement token caching** to reduce authentication overhead
4. **Validate configuration** at application startup
5. **Use separate configurations** for different environments
6. **Rotate credentials regularly** for security
7. **Never commit credentials** to version control

## Next Steps

- [Catalog Synchronization](Catalog-Synchronization)
- [Index Operations](Index-Operations)
- [Search Guide](Search)
- [Tracking Events](Tracking-Events)
