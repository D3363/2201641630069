# Affordmed Evaluation Service Client

This project provides a TypeScript implementation for interacting with the Affordmed Evaluation Service, including authentication and logging functionality.

## Features

- **Authentication Service**: Handles token generation and management
- **Logging Service**: Provides structured logging with different log levels
- **Type Safety**: Full TypeScript support with proper type definitions
- **Error Handling**: Comprehensive error handling and validation

## Installation

```bash
npm install
```

## Usage

### Authentication

The authentication service handles token generation and management automatically. It will cache the token and refresh it when needed.

```typescript
import { authenticate } from './services/authService';

// Get authentication token (automatically caches and refreshes)
const token = await authenticate();
```

### Logging

The logging service provides different log levels and enforces type safety for stack and package combinations.

```typescript
import { logDebug, logInfo, logWarn, logError, logFatal } from './services/loggingService';

// Basic logging
await logInfo('backend', 'service', 'Application started');

// Error logging with error object
try {
  // Your code here
} catch (error) {
  await logError('backend', 'handler', 'Failed to process request', error as Error);
}
```

### Available Log Levels
- `debug`: Detailed debug information
- `info`: General application flow information
- `warn`: Potentially harmful situations
- `error`: Error events that might still allow the application to continue running
- `fatal`: Very severe error events that will presumably lead the application to abort

### Available Packages by Stack

#### Backend
- cache
- controller
- cron_job
- db
- domain
- handler
- repository
- route
- service

#### Frontend
- api

#### Shared (Both)
- auth
- config
- middleware
- utils

## Example

See `src/examples/exampleUsage.ts` for a complete example of how to use the logging service.

## Configuration

Update the authentication details in `src/services/authService.ts` if needed.

## License

Proprietary - Afford Medical Technologies Pvt. Ltd.

