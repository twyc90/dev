# Functions Documentation

This document provides comprehensive documentation for all utility functions in the project.

## Table of Contents

- [String Functions](#string-functions)
- [Data Processing Functions](#data-processing-functions)
- [Date Functions](#date-functions)
- [Validation Functions](#validation-functions)
- [Performance Functions](#performance-functions)
- [Type Utilities](#type-utilities)

## String Functions

### `mainFunction(input: string): string`

The main entry point function that processes input strings.

**Parameters:**
- `input` (string): The input string to process

**Returns:**
- `string`: The processed result with a prefix

**Example:**
```javascript
import { mainFunction } from './src/main';

const result = mainFunction('Hello World');
console.log(result); // "Processed: Hello World"
```

**Error Cases:**
- Throws `TypeError` if input is not a string
- Throws `Error` if input is empty or null

---

### `capitalizeFirst(str: string): string`

Capitalizes the first letter of a string.

**Parameters:**
- `str` (string): Input string

**Returns:**
- `string`: String with first letter capitalized

**Example:**
```javascript
import { capitalizeFirst } from './src/functions';

capitalizeFirst('hello world'); // "Hello world"
capitalizeFirst('WORLD'); // "WORLD"
```

---

### `truncateString(str: string, maxLength: number, suffix?: string): string`

Truncates a string to a specified length with optional suffix.

**Parameters:**
- `str` (string): Input string
- `maxLength` (number): Maximum length
- `suffix` (string, optional): Suffix to add, defaults to "..."

**Returns:**
- `string`: Truncated string

**Example:**
```javascript
import { truncateString } from './src/functions';

truncateString('This is a very long string', 20); // "This is a very lon..."
truncateString('Short', 10); // "Short"
truncateString('Long text', 8, '...'); // "Long..."
```

---

## Data Processing Functions

### `processData(data: any[]): ProcessedResult`

Processes an array of data and returns structured results.

**Parameters:**
- `data` (any[]): Array of data to process

**Returns:**
- `ProcessedResult`: Object containing processed data and metadata

**Example:**
```javascript
import { processData } from './src/functions';

const data = [1, 2, 3, 4, 5];
const result = processData(data);
// Returns: { processed: [2, 4, 6, 8, 10], count: 5, sum: 30 }
```

---

### `filterData(data: any[], predicate: Function): any[]`

Filters an array based on a predicate function.

**Parameters:**
- `data` (any[]): Array to filter
- `predicate` (Function): Filter function that returns boolean

**Returns:**
- `any[]`: Filtered array

**Example:**
```javascript
import { filterData } from './src/functions';

const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenNumbers = filterData(numbers, (num) => num % 2 === 0);
console.log(evenNumbers); // [2, 4, 6, 8, 10]

const users = [
  { name: 'John', age: 30 },
  { name: 'Jane', age: 25 },
  { name: 'Bob', age: 35 }
];
const adults = filterData(users, (user) => user.age >= 30);
```

---

### `sortData(data: any[], key?: string, direction?: 'asc' | 'desc'): any[]`

Sorts an array of objects or primitives.

**Parameters:**
- `data` (any[]): Array to sort
- `key` (string, optional): Property key to sort by (for objects)
- `direction` ('asc' | 'desc', optional): Sort direction, defaults to 'asc'

**Returns:**
- `any[]`: Sorted array

**Example:**
```javascript
import { sortData } from './src/functions';

const users = [
  { name: 'John', age: 30 },
  { name: 'Jane', age: 25 },
  { name: 'Bob', age: 35 }
];

const sortedByAge = sortData(users, 'age', 'desc');
const sortedByName = sortData(users, 'name');
const sortedNumbers = sortData([3, 1, 4, 1, 5, 9, 2, 6]);
```

---

### `groupBy(data: any[], key: string): Record<string, any[]>`

Groups array items by a specified key.

**Parameters:**
- `data` (any[]): Array to group
- `key` (string): Key to group by

**Returns:**
- `Record<string, any[]>`: Grouped data

**Example:**
```javascript
import { groupBy } from './src/functions';

const users = [
  { name: 'John', department: 'Engineering', age: 30 },
  { name: 'Jane', department: 'Marketing', age: 25 },
  { name: 'Bob', department: 'Engineering', age: 35 },
  { name: 'Alice', department: 'Marketing', age: 28 }
];

const groupedByDept = groupBy(users, 'department');
// Returns:
// {
//   Engineering: [
//     { name: 'John', department: 'Engineering', age: 30 },
//     { name: 'Bob', department: 'Engineering', age: 35 }
//   ],
//   Marketing: [
//     { name: 'Jane', department: 'Marketing', age: 25 },
//     { name: 'Alice', department: 'Marketing', age: 28 }
//   ]
// }
```

---

## Date Functions

### `formatDate(date: Date, format: string): string`

Formats a date according to the specified format string.

**Parameters:**
- `date` (Date): The date to format
- `format` (string): Format string pattern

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
formatDate(date, 'YYYY-MM-DD HH:mm'); // "2024-01-15 10:30"
formatDate(date, 'MM/DD/YYYY'); // "01/15/2024"
formatDate(date, 'DD MMM YYYY'); // "15 Jan 2024"
```

---

### `parseDate(dateString: string, format?: string): Date`

Parses a date string into a Date object.

**Parameters:**
- `dateString` (string): Date string to parse
- `format` (string, optional): Expected format

**Returns:**
- `Date`: Parsed date object

**Example:**
```javascript
import { parseDate } from './src/functions';

parseDate('2024-01-15'); // Date object
parseDate('01/15/2024', 'MM/DD/YYYY'); // Date object
parseDate('15 Jan 2024', 'DD MMM YYYY'); // Date object
```

---

### `getRelativeTime(date: Date): string`

Returns a human-readable relative time string.

**Parameters:**
- `date` (Date): Date to get relative time for

**Returns:**
- `string`: Relative time string

**Example:**
```javascript
import { getRelativeTime } from './src/functions';

const now = new Date();
const past = new Date(now.getTime() - 60000); // 1 minute ago
const future = new Date(now.getTime() + 3600000); // 1 hour from now

getRelativeTime(past); // "1 minute ago"
getRelativeTime(future); // "in 1 hour"
getRelativeTime(now); // "just now"
```

---

## Validation Functions

### `validateEmail(email: string): boolean`

Validates an email address format.

**Parameters:**
- `email` (string): Email address to validate

**Returns:**
- `boolean`: True if email is valid, false otherwise

**Example:**
```javascript
import { validateEmail } from './src/functions';

validateEmail('user@example.com'); // true
validateEmail('user.name@domain.co.uk'); // true
validateEmail('invalid-email'); // false
validateEmail('@example.com'); // false
```

---

### `validatePhone(phone: string, country?: string): boolean`

Validates a phone number format.

**Parameters:**
- `phone` (string): Phone number to validate
- `country` (string, optional): Country code for validation

**Returns:**
- `boolean`: True if phone is valid, false otherwise

**Example:**
```javascript
import { validatePhone } from './src/functions';

validatePhone('+1-555-123-4567'); // true
validatePhone('555-123-4567', 'US'); // true
validatePhone('invalid'); // false
```

---

### `validateURL(url: string): boolean`

Validates a URL format.

**Parameters:**
- `url` (string): URL to validate

**Returns:**
- `boolean`: True if URL is valid, false otherwise

**Example:**
```javascript
import { validateURL } from './src/functions';

validateURL('https://example.com'); // true
validateURL('http://localhost:3000'); // true
validateURL('not-a-url'); // false
```

---

## Performance Functions

### `debounce(func: Function, delay: number): Function`

Creates a debounced version of a function.

**Parameters:**
- `func` (Function): Function to debounce
- `delay` (number): Delay in milliseconds

**Returns:**
- `Function`: Debounced function

**Example:**
```javascript
import { debounce } from './src/functions';

const performSearch = (query) => {
  console.log('Searching for:', query);
  // API call or heavy computation
};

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

**Parameters:**
- `func` (Function): Function to throttle
- `limit` (number): Time limit in milliseconds

**Returns:**
- `Function`: Throttled function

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

### `memoize(func: Function, resolver?: Function): Function`

Creates a memoized version of a function.

**Parameters:**
- `func` (Function): Function to memoize
- `resolver` (Function, optional): Function to generate cache key

**Returns:**
- `Function`: Memoized function

**Example:**
```javascript
import { memoize } from './src/functions';

const expensiveCalculation = (n) => {
  console.log('Computing...');
  return n * n;
};

const memoizedCalc = memoize(expensiveCalculation);

memoizedCalc(5); // "Computing..." -> 25
memoizedCalc(5); // 25 (cached, no "Computing..." message)
memoizedCalc(6); // "Computing..." -> 36
```

---

## Type Utilities

### `isObject(value: any): boolean`

Checks if a value is an object.

**Parameters:**
- `value` (any): Value to check

**Returns:**
- `boolean`: True if value is an object

**Example:**
```javascript
import { isObject } from './src/functions';

isObject({}); // true
isObject([]); // true
isObject(null); // false
isObject('string'); // false
isObject(42); // false
```

---

### `isArray(value: any): boolean`

Checks if a value is an array.

**Parameters:**
- `value` (any): Value to check

**Returns:**
- `boolean`: True if value is an array

**Example:**
```javascript
import { isArray } from './src/functions';

isArray([]); // true
isArray([1, 2, 3]); // true
isArray({}); // false
isArray('string'); // false
```

---

### `deepClone(obj: any): any`

Creates a deep clone of an object.

**Parameters:**
- `obj` (any): Object to clone

**Returns:**
- `any`: Deep cloned object

**Example:**
```javascript
import { deepClone } from './src/functions';

const original = {
  name: 'John',
  address: {
    city: 'New York',
    country: 'USA'
  },
  hobbies: ['reading', 'swimming']
};

const cloned = deepClone(original);
cloned.address.city = 'Los Angeles';
cloned.hobbies.push('coding');

console.log(original.address.city); // "New York"
console.log(original.hobbies); // ["reading", "swimming"]
console.log(cloned.address.city); // "Los Angeles"
console.log(cloned.hobbies); // ["reading", "swimming", "coding"]
```

---

## Error Handling

### Custom Error Classes

```typescript
class ValidationError extends Error {
  constructor(message: string, field?: string) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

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

## Testing Functions

### Unit Test Examples

```javascript
import { mainFunction, processData, validateEmail } from './src/functions';

describe('Utility Functions', () => {
  test('mainFunction should process input correctly', () => {
    const input = 'Hello World';
    const result = mainFunction(input);
    expect(result).toBe('Processed: Hello World');
  });

  test('processData should handle empty arrays', () => {
    const result = processData([]);
    expect(result.processed).toEqual([]);
    expect(result.count).toBe(0);
  });

  test('validateEmail should validate correct emails', () => {
    expect(validateEmail('user@example.com')).toBe(true);
    expect(validateEmail('invalid-email')).toBe(false);
  });
});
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

This functions documentation provides comprehensive coverage of all utility functions with practical examples and usage patterns.