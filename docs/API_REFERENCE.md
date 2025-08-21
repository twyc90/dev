# API Reference

This document provides comprehensive documentation for all public APIs in the project.

## Table of Contents

- [Core API](#core-api)
- [Data Processing API](#data-processing-api)
- [Utility API](#utility-api)
- [Error Handling](#error-handling)
- [Type Definitions](#type-definitions)

## Core API

### `mainFunction(input: string): string`

The main entry point function that processes input strings.

**Signature:**
```typescript
function mainFunction(input: string): string
```

**Parameters:**
- `input` (string, required): The input string to process

**Returns:**
- `string`: The processed result with a prefix

**Description:**
This function takes a string input and returns a processed version with a "Processed: " prefix. It's the primary entry point for string processing operations.

**Example:**
```javascript
import { mainFunction } from './src/main';

const result = mainFunction('Hello World');
console.log(result); // Output: "Processed: Hello World"
```

**Error Cases:**
- Throws `TypeError` if input is not a string
- Throws `Error` if input is empty or null

**Performance:**
- Time complexity: O(1)
- Space complexity: O(n) where n is input length

---

### `processData(data: any[]): ProcessedResult`

Processes an array of data and returns structured results.

**Signature:**
```typescript
function processData(data: any[]): ProcessedResult
```

**Parameters:**
- `data` (any[], required): Array of data to process

**Returns:**
- `ProcessedResult`: Object containing processed data and metadata

**Description:**
This function processes an array of data by doubling each numeric value and calculating metadata including count and sum. It's designed for batch data processing operations.

**Example:**
```javascript
import { processData } from './src/functions';

const data = [1, 2, 3, 4, 5];
const result = processData(data);
console.log(result);
// Output: {
//   processed: [2, 4, 6, 8, 10],
//   count: 5,
//   sum: 30
// }
```

**Error Cases:**
- Throws `TypeError` if data is not an array
- Throws `Error` if data contains non-numeric values

**Performance:**
- Time complexity: O(n) where n is array length
- Space complexity: O(n) for the processed array

---

## Data Processing API

### `filterData(data: any[], predicate: Function): any[]`

Filters an array based on a predicate function.

**Signature:**
```typescript
function filterData<T>(data: T[], predicate: (item: T, index: number) => boolean): T[]
```

**Parameters:**
- `data` (T[], required): Array to filter
- `predicate` (Function, required): Filter function that returns boolean

**Returns:**
- `T[]`: Filtered array

**Example:**
```javascript
import { filterData } from './src/functions';

const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenNumbers = filterData(numbers, (num) => num % 2 === 0);
console.log(evenNumbers); // Output: [2, 4, 6, 8, 10]
```

---

### `sortData(data: any[], key?: string, direction?: 'asc' | 'desc'): any[]`

Sorts an array of objects or primitives.

**Signature:**
```typescript
function sortData<T>(
  data: T[], 
  key?: keyof T, 
  direction?: 'asc' | 'desc'
): T[]
```

**Parameters:**
- `data` (T[], required): Array to sort
- `key` (keyof T, optional): Property key to sort by (for objects)
- `direction` ('asc' | 'desc', optional): Sort direction, defaults to 'asc'

**Returns:**
- `T[]`: Sorted array

**Example:**
```javascript
import { sortData } from './src/functions';

const users = [
  { name: 'John', age: 30 },
  { name: 'Jane', age: 25 },
  { name: 'Bob', age: 35 }
];

const sortedByAge = sortData(users, 'age', 'desc');
console.log(sortedByAge);
// Output: [
//   { name: 'Bob', age: 35 },
//   { name: 'John', age: 30 },
//   { name: 'Jane', age: 25 }
// ]
```

---

## Utility API

### `formatDate(date: Date, format: string): string`

Formats a date according to the specified format string.

**Signature:**
```typescript
function formatDate(date: Date, format: string): string
```

**Parameters:**
- `date` (Date, required): The date to format
- `format` (string, required): Format string pattern

**Returns:**
- `string`: Formatted date string

**Supported Format Patterns:**
- `YYYY`: 4-digit year
- `MM`: 2-digit month (01-12)
- `DD`: 2-digit day (01-31)
- `HH`: 2-digit hour (00-23)
- `mm`: 2-digit minute (00-59)
- `ss`: 2-digit second (00-59)

**Example:**
```javascript
import { formatDate } from './src/functions';

const date = new Date('2024-01-15T10:30:00');
const formatted = formatDate(date, 'YYYY-MM-DD HH:mm');
console.log(formatted); // Output: "2024-01-15 10:30"
```

---

### `validateEmail(email: string): boolean`

Validates an email address format.

**Signature:**
```typescript
function validateEmail(email: string): boolean
```

**Parameters:**
- `email` (string, required): Email address to validate

**Returns:**
- `boolean`: True if email is valid, false otherwise

**Validation Rules:**
- Must contain exactly one @ symbol
- Local part must not be empty
- Domain must not be empty
- Domain must contain at least one dot
- TLD must be at least 2 characters

**Example:**
```javascript
import { validateEmail } from './src/functions';

const validEmails = [
  'user@example.com',
  'user.name@domain.co.uk',
  'user+tag@example.org'
];

const invalidEmails = [
  'invalid-email',
  '@example.com',
  'user@',
  'user@.com'
];

validEmails.forEach(email => {
  console.log(`${email}: ${validateEmail(email)}`);
});
// Output:
// user@example.com: true
// user.name@domain.co.uk: true
// user+tag@example.org: true
```

---

### `debounce(func: Function, delay: number): Function`

Creates a debounced version of a function.

**Signature:**
```typescript
function debounce<T extends (...args: any[]) => any>(
  func: T, 
  delay: number
): (...args: Parameters<T>) => void
```

**Parameters:**
- `func` (Function, required): Function to debounce
- `delay` (number, required): Delay in milliseconds

**Returns:**
- `Function`: Debounced function that delays execution

**Description:**
The debounced function will only execute after the specified delay has passed since the last time it was invoked. This is useful for limiting the rate of function calls, especially for expensive operations like API calls or DOM updates.

**Example:**
```javascript
import { debounce } from './src/functions';

// Expensive search operation
const performSearch = (query) => {
  console.log('Searching for:', query);
  // API call or heavy computation
};

// Debounce the search function
const debouncedSearch = debounce(performSearch, 300);

// Multiple rapid calls
debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc');
// Only the last call will execute after 300ms
```

---

### `throttle(func: Function, limit: number): Function`

Creates a throttled version of a function.

**Signature:**
```typescript
function throttle<T extends (...args: any[]) => any>(
  func: T, 
  limit: number
): (...args: Parameters<T>) => void
```

**Parameters:**
- `func` (Function, required): Function to throttle
- `limit` (number, required): Time limit in milliseconds

**Returns:**
- `Function`: Throttled function that limits execution frequency

**Description:**
The throttled function will execute at most once per specified time limit. This is useful for ensuring a function doesn't execute more frequently than necessary.

**Example:**
```javascript
import { throttle } from './src/functions';

const handleScroll = (event) => {
  console.log('Scroll position:', window.scrollY);
};

const throttledScroll = throttle(handleScroll, 100);

// This will execute at most once every 100ms
window.addEventListener('scroll', throttledScroll);
```

---

## Error Handling

### Error Types

The API uses several custom error types for different scenarios:

#### `ValidationError`
Thrown when input validation fails.

```typescript
class ValidationError extends Error {
  constructor(message: string, field?: string) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}
```

#### `ProcessingError`
Thrown when data processing fails.

```typescript
class ProcessingError extends Error {
  constructor(message: string, data?: any) {
    super(message);
    this.name = 'ProcessingError';
    this.data = data;
  }
}
```

### Error Handling Examples

```javascript
import { mainFunction, processData } from './src/main';

try {
  const result = mainFunction('Hello World');
  console.log('Success:', result);
} catch (error) {
  if (error.name === 'ValidationError') {
    console.error('Validation failed:', error.message);
  } else if (error.name === 'ProcessingError') {
    console.error('Processing failed:', error.message);
  } else {
    console.error('Unexpected error:', error.message);
  }
}
```

---

## Type Definitions

### Core Types

```typescript
// Main function result
type MainFunctionResult = string;

// Data processing result
interface ProcessedResult {
  processed: number[];
  count: number;
  sum: number;
  average?: number;
}

// Component props
interface ComponentProps {
  title: string;
  onClick?: () => void;
  disabled?: boolean;
  className?: string;
}

// API response
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
  timestamp: string;
}
```

### Generic Types

```typescript
// Generic filter function
type FilterPredicate<T> = (item: T, index: number) => boolean;

// Generic sort function
type SortDirection = 'asc' | 'desc';

// Generic data processor
interface DataProcessor<T, R> {
  process(data: T): R;
  validate(data: T): boolean;
}
```

---

## Performance Considerations

### Memory Usage
- Functions that return new arrays create new memory allocations
- Large datasets should be processed in chunks
- Consider using generators for memory-intensive operations

### Time Complexity
- Most operations are O(n) where n is the data size
- Sorting operations are O(n log n)
- Validation operations are O(1)

### Optimization Tips
- Use `debounce` for expensive operations
- Process data in batches for large datasets
- Cache results when possible
- Use appropriate data structures for the task

---

## Browser Compatibility

The API is designed to work in modern browsers with the following support:

- **ES6+**: Arrow functions, destructuring, template literals
- **ES2017+**: Async/await, Object.entries, Object.values
- **ES2020+**: Optional chaining, nullish coalescing

For older browser support, consider using a transpiler like Babel.

---

## Testing

### Unit Tests
All API functions include comprehensive unit tests covering:
- Happy path scenarios
- Edge cases
- Error conditions
- Performance benchmarks

### Integration Tests
API integration tests verify:
- Function composition
- Error propagation
- Performance under load
- Browser compatibility

### Example Test
```javascript
import { mainFunction } from './src/main';

describe('mainFunction', () => {
  test('should process valid input', () => {
    const result = mainFunction('test');
    expect(result).toBe('Processed: test');
  });

  test('should throw error for invalid input', () => {
    expect(() => mainFunction(null)).toThrow(ValidationError);
  });
});
```