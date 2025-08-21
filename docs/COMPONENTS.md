# Components Documentation

This document provides comprehensive documentation for all React components in the project.

## Table of Contents

- [Component Overview](#component-overview)
- [MainComponent](#maincomponent)
- [DataTable](#datatable)
- [FormField](#formfield)
- [Button](#button)
- [Modal](#modal)
- [LoadingSpinner](#loadingspinner)
- [Component Composition](#component-composition)
- [Styling and Theming](#styling-and-theming)
- [Accessibility](#accessibility)

## Component Overview

All components in this project follow React best practices and include:
- TypeScript support with proper type definitions
- Comprehensive prop validation
- Accessibility features (ARIA labels, keyboard navigation)
- Responsive design
- Customizable styling through CSS-in-JS or CSS modules
- Comprehensive testing coverage

## MainComponent

A React component that serves as the main UI element for the application.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `title` | `string` | ✅ | - | The component title displayed in the header |
| `onClick` | `() => void` | ❌ | `undefined` | Click handler function |
| `disabled` | `boolean` | ❌ | `false` | Whether the component is disabled |
| `className` | `string` | ❌ | `''` | Additional CSS classes |
| `children` | `ReactNode` | ❌ | `undefined` | Child elements to render |
| `variant` | `'primary' \| 'secondary' \| 'outline'` | ❌ | `'primary'` | Visual variant of the component |

### TypeScript Interface

```typescript
interface MainComponentProps {
  title: string;
  onClick?: () => void;
  disabled?: boolean;
  className?: string;
  children?: React.ReactNode;
  variant?: 'primary' | 'secondary' | 'outline';
}
```

### Basic Usage

```jsx
import { MainComponent } from './src/components/MainComponent';

function App() {
  const handleClick = () => {
    console.log('Component clicked!');
  };

  return (
    <MainComponent
      title="My Application"
      onClick={handleClick}
      variant="primary"
    >
      <p>This is the main content area.</p>
    </MainComponent>
  );
}
```

### Advanced Usage with State

```jsx
import React, { useState } from 'react';
import { MainComponent } from './src/components/MainComponent';

function App() {
  const [isDisabled, setIsDisabled] = useState(false);
  const [clickCount, setClickCount] = useState(0);

  const handleClick = () => {
    setClickCount(prev => prev + 1);
    console.log(`Clicked ${clickCount + 1} times`);
  };

  const toggleDisabled = () => {
    setIsDisabled(prev => !prev);
  };

  return (
    <div>
      <button onClick={toggleDisabled}>
        {isDisabled ? 'Enable' : 'Disable'} Component
      </button>
      
      <MainComponent
        title={`Click Counter: ${clickCount}`}
        onClick={handleClick}
        disabled={isDisabled}
        variant={clickCount % 2 === 0 ? 'primary' : 'secondary'}
      >
        <p>Click the component to increment the counter!</p>
        <p>Current count: {clickCount}</p>
      </MainComponent>
    </div>
  );
}
```

### Styling Examples

```jsx
import { MainComponent } from './src/components/MainComponent';
import './styles.css';

function App() {
  return (
    <div className="app-container">
      <MainComponent
        title="Custom Styled Component"
        className="custom-main-component"
        variant="outline"
      >
        <div className="content-wrapper">
          <h3>Custom Content</h3>
          <p>This component has custom styling applied.</p>
        </div>
      </MainComponent>
    </div>
  );
}
```

### CSS for Custom Styling

```css
.custom-main-component {
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.custom-main-component:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.content-wrapper {
  padding: 20px;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  border-radius: 8px;
}
```

---

## DataTable

A reusable table component for displaying tabular data with sorting, filtering, and pagination capabilities.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `data` | `T[]` | ✅ | - | Array of objects to display |
| `columns` | `ColumnDef<T>[]` | ✅ | - | Column definitions |
| `sortable` | `boolean` | ❌ | `false` | Enable sorting functionality |
| `onRowClick` | `(row: T) => void` | ❌ | `undefined` | Row click handler |
| `pagination` | `PaginationConfig` | ❌ | `undefined` | Pagination configuration |
| `loading` | `boolean` | ❌ | `false` | Show loading state |
| `emptyMessage` | `string` | ❌ | `'No data available'` | Message when no data |
| `className` | `string` | ❌ | `''` | Additional CSS classes |

### TypeScript Interfaces

```typescript
interface ColumnDef<T> {
  key: keyof T;
  label: string;
  sortable?: boolean;
  width?: string | number;
  render?: (value: T[keyof T], row: T) => React.ReactNode;
}

interface PaginationConfig {
  currentPage: number;
  pageSize: number;
  totalItems: number;
  onPageChange: (page: number) => void;
}

interface DataTableProps<T> {
  data: T[];
  columns: ColumnDef<T>[];
  sortable?: boolean;
  onRowClick?: (row: T) => void;
  pagination?: PaginationConfig;
  loading?: boolean;
  emptyMessage?: string;
  className?: string;
}
```

### Basic Usage

```jsx
import { DataTable } from './src/components/DataTable';

const columns = [
  { key: 'name', label: 'Name' },
  { key: 'age', label: 'Age' },
  { key: 'email', label: 'Email' },
  { key: 'status', label: 'Status' }
];

const data = [
  { name: 'John Doe', age: 30, email: 'john@example.com', status: 'Active' },
  { name: 'Jane Smith', age: 25, email: 'jane@example.com', status: 'Inactive' },
  { name: 'Bob Johnson', age: 35, email: 'bob@example.com', status: 'Active' }
];

function App() {
  return (
    <DataTable
      data={data}
      columns={columns}
      sortable={true}
      onRowClick={(row) => console.log('Clicked row:', row)}
    />
  );
}
```

### Advanced Usage with Custom Rendering

```jsx
import React, { useState } from 'react';
import { DataTable } from './src/components/DataTable';

const columns = [
  { 
    key: 'name', 
    label: 'Name',
    render: (value, row) => (
      <div className="name-cell">
        <img src={row.avatar} alt={value} className="avatar" />
        <span className="name">{value}</span>
      </div>
    )
  },
  { 
    key: 'age', 
    label: 'Age',
    sortable: true,
    render: (value) => (
      <span className={`age age-${value < 30 ? 'young' : 'adult'}`}>
        {value} years
      </span>
    )
  },
  { 
    key: 'status', 
    label: 'Status',
    render: (value) => (
      <span className={`status-badge status-${value.toLowerCase()}`}>
        {value}
      </span>
    )
  },
  {
    key: 'actions',
    label: 'Actions',
    render: (_, row) => (
      <div className="action-buttons">
        <button onClick={() => handleEdit(row)}>Edit</button>
        <button onClick={() => handleDelete(row)}>Delete</button>
      </div>
    )
  }
];

function App() {
  const [currentPage, setCurrentPage] = useState(1);
  const [sortField, setSortField] = useState('name');
  const [sortDirection, setSortDirection] = useState('asc');

  const handleSort = (field) => {
    if (sortField === field) {
      setSortDirection(sortDirection === 'asc' ? 'desc' : 'asc');
    } else {
      setSortField(field);
      setSortDirection('asc');
    }
  };

  const handlePageChange = (page) => {
    setCurrentPage(page);
  };

  return (
    <DataTable
      data={data}
      columns={columns}
      sortable={true}
      onRowClick={(row) => console.log('Row clicked:', row)}
      pagination={{
        currentPage,
        pageSize: 10,
        totalItems: data.length,
        onPageChange: handlePageChange
      }}
      className="custom-data-table"
    />
  );
}
```

### Custom Styling for DataTable

```css
.custom-data-table {
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.custom-data-table th {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-weight: 600;
  padding: 16px 12px;
}

.custom-data-table td {
  padding: 12px;
  border-bottom: 1px solid #f0f0f0;
}

.custom-data-table tr:hover {
  background-color: #f8f9fa;
}

.name-cell {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.status-active {
  background-color: #d4edda;
  color: #155724;
}

.status-inactive {
  background-color: #f8d7da;
  color: #721c24;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.action-buttons button {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

.action-buttons button:first-child {
  background-color: #007bff;
  color: white;
}

.action-buttons button:last-child {
  background-color: #dc3545;
  color: white;
}
```

---

## FormField

A reusable form field component that handles input validation and styling.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `label` | `string` | ✅ | - | Field label |
| `name` | `string` | ✅ | - | Field name for form handling |
| `type` | `'text' \| 'email' \| 'password' \| 'number' \| 'textarea'` | ❌ | `'text'` | Input type |
| `value` | `string \| number` | ✅ | - | Field value |
| `onChange` | `(value: string \| number) => void` | ✅ | - | Change handler |
| `placeholder` | `string` | ❌ | `''` | Placeholder text |
| `required` | `boolean` | ❌ | `false` | Whether field is required |
| `error` | `string` | ❌ | `undefined` | Error message to display |
| `disabled` | `boolean` | ❌ | `false` | Whether field is disabled |
| `className` | `string` | ❌ | `''` | Additional CSS classes |

### TypeScript Interface

```typescript
interface FormFieldProps {
  label: string;
  name: string;
  type?: 'text' | 'email' | 'password' | 'number' | 'textarea';
  value: string | number;
  onChange: (value: string | number) => void;
  placeholder?: string;
  required?: boolean;
  error?: string;
  disabled?: boolean;
  className?: string;
}
```

### Basic Usage

```jsx
import React, { useState } from 'react';
import { FormField } from './src/components/FormField';

function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const [errors, setErrors] = useState({});

  const handleChange = (name, value) => {
    setFormData(prev => ({ ...prev, [name]: value }));
    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: undefined }));
    }
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Validation logic here
    console.log('Form submitted:', formData);
  };

  return (
    <form onSubmit={handleSubmit} className="contact-form">
      <FormField
        label="Name"
        name="name"
        type="text"
        value={formData.name}
        onChange={(value) => handleChange('name', value)}
        placeholder="Enter your name"
        required={true}
        error={errors.name}
      />

      <FormField
        label="Email"
        name="email"
        type="email"
        value={formData.email}
        onChange={(value) => handleChange('email', value)}
        placeholder="Enter your email"
        required={true}
        error={errors.email}
      />

      <FormField
        label="Message"
        name="message"
        type="textarea"
        value={formData.message}
        onChange={(value) => handleChange('message', value)}
        placeholder="Enter your message"
        required={true}
        error={errors.message}
      />

      <button type="submit" className="submit-button">
        Send Message
      </button>
    </form>
  );
}
```

### Advanced Usage with Validation

```jsx
import React, { useState, useEffect } from 'react';
import { FormField } from './src/components/FormField';
import { validateEmail } from './src/functions';

function AdvancedForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });

  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validateField = (name, value) => {
    switch (name) {
      case 'username':
        if (value.length < 3) {
          return 'Username must be at least 3 characters long';
        }
        if (!/^[a-zA-Z0-9_]+$/.test(value)) {
          return 'Username can only contain letters, numbers, and underscores';
        }
        break;
      
      case 'email':
        if (!validateEmail(value)) {
          return 'Please enter a valid email address';
        }
        break;
      
      case 'password':
        if (value.length < 8) {
          return 'Password must be at least 8 characters long';
        }
        if (!/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(value)) {
          return 'Password must contain at least one lowercase letter, one uppercase letter, and one number';
        }
        break;
      
      case 'confirmPassword':
        if (value !== formData.password) {
          return 'Passwords do not match';
        }
        break;
      
      default:
        return undefined;
    }
    return undefined;
  };

  const handleChange = (name, value) => {
    setFormData(prev => ({ ...prev, [name]: value }));
    
    // Validate field if it has been touched
    if (touched[name]) {
      const error = validateField(name, value);
      setErrors(prev => ({ ...prev, [name]: error }));
    }
  };

  const handleBlur = (name) => {
    setTouched(prev => ({ ...prev, [name]: true }));
    const error = validateField(name, formData[name]);
    setErrors(prev => ({ ...prev, [name]: error }));
  };

  const isFormValid = () => {
    return Object.keys(errors).every(key => !errors[key]) &&
           Object.keys(formData).every(key => formData[key] !== '');
  };

  return (
    <form className="advanced-form">
      <FormField
        label="Username"
        name="username"
        type="text"
        value={formData.username}
        onChange={(value) => handleChange('username', value)}
        onBlur={() => handleBlur('username')}
        placeholder="Choose a username"
        required={true}
        error={errors.username}
        className={touched.username ? 'touched' : ''}
      />

      <FormField
        label="Email"
        name="email"
        type="email"
        value={formData.email}
        onChange={(value) => handleChange('email', value)}
        onBlur={() => handleBlur('email')}
        placeholder="Enter your email"
        required={true}
        error={errors.email}
        className={touched.email ? 'touched' : ''}
      />

      <FormField
        label="Password"
        name="password"
        type="password"
        value={formData.password}
        onChange={(value) => handleChange('password', value)}
        onBlur={() => handleBlur('password')}
        placeholder="Create a password"
        required={true}
        error={errors.password}
        className={touched.password ? 'touched' : ''}
      />

      <FormField
        label="Confirm Password"
        name="confirmPassword"
        type="password"
        value={formData.confirmPassword}
        onChange={(value) => handleChange('confirmPassword', value)}
        onBlur={() => handleBlur('confirmPassword')}
        placeholder="Confirm your password"
        required={true}
        error={errors.confirmPassword}
        className={touched.confirmPassword ? 'touched' : ''}
      />

      <button 
        type="submit" 
        disabled={!isFormValid()}
        className="submit-button"
      >
        Create Account
      </button>
    </form>
  );
}
```

---

## Button

A customizable button component with multiple variants and states.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `children` | `ReactNode` | ✅ | - | Button content |
| `onClick` | `() => void` | ❌ | `undefined` | Click handler |
| `variant` | `'primary' \| 'secondary' \| 'outline' \| 'ghost' \| 'danger'` | ❌ | `'primary'` | Visual variant |
| `size` | `'small' \| 'medium' \| 'large'` | ❌ | `'medium'` | Button size |
| `disabled` | `boolean` | ❌ | `false` | Whether button is disabled |
| `loading` | `boolean` | ❌ | `false` | Show loading state |
| `type` | `'button' \| 'submit' \| 'reset'` | ❌ | `'button'` | Button type |
| `className` | `string` | ❌ | `''` | Additional CSS classes |

### Usage Examples

```jsx
import React, { useState } from 'react';
import { Button } from './src/components/Button';

function ButtonExamples() {
  const [isLoading, setIsLoading] = useState(false);

  const handleAsyncAction = async () => {
    setIsLoading(true);
    try {
      await new Promise(resolve => setTimeout(resolve, 2000));
      console.log('Action completed!');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="button-examples">
      <h3>Button Variants</h3>
      <div className="button-row">
        <Button variant="primary">Primary</Button>
        <Button variant="secondary">Secondary</Button>
        <Button variant="outline">Outline</Button>
        <Button variant="ghost">Ghost</Button>
        <Button variant="danger">Danger</Button>
      </div>

      <h3>Button Sizes</h3>
      <div className="button-row">
        <Button size="small">Small</Button>
        <Button size="medium">Medium</Button>
        <Button size="large">Large</Button>
      </div>

      <h3>Button States</h3>
      <div className="button-row">
        <Button disabled>Disabled</Button>
        <Button loading={isLoading} onClick={handleAsyncAction}>
          {isLoading ? 'Loading...' : 'Async Action'}
        </Button>
      </div>

      <h3>Button Types</h3>
      <div className="button-row">
        <Button type="button">Button</Button>
        <Button type="submit">Submit</Button>
        <Button type="reset">Reset</Button>
      </div>
    </div>
  );
}
```

---

## Modal

A modal dialog component for overlaying content on the page.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `isOpen` | `boolean` | ✅ | - | Whether modal is visible |
| `onClose` | `() => void` | ✅ | - | Close handler |
| `title` | `string` | ❌ | `''` | Modal title |
| `children` | `ReactNode` | ✅ | - | Modal content |
| `size` | `'small' \| 'medium' \| 'large' \| 'full'` | ❌ | `'medium'` | Modal size |
| `closeOnOverlayClick` | `boolean` | ❌ | `true` | Close on overlay click |
| `closeOnEscape` | `boolean` | ❌ | `true` | Close on Escape key |
| `className` | `string` | ❌ | `''` | Additional CSS classes |

### Usage Example

```jsx
import React, { useState } from 'react';
import { Modal } from './src/components/Modal';
import { Button } from './src/components/Button';

function ModalExample() {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [modalSize, setModalSize] = useState('medium');

  const openModal = (size = 'medium') => {
    setModalSize(size);
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
  };

  return (
    <div>
      <div className="modal-controls">
        <Button onClick={() => openModal('small')}>Small Modal</Button>
        <Button onClick={() => openModal('medium')}>Medium Modal</Button>
        <Button onClick={() => openModal('large')}>Large Modal</Button>
        <Button onClick={() => openModal('full')}>Full Modal</Button>
      </div>

      <Modal
        isOpen={isModalOpen}
        onClose={closeModal}
        title={`${modalSize.charAt(0).toUpperCase() + modalSize.slice(1)} Modal`}
        size={modalSize}
        closeOnOverlayClick={true}
        closeOnEscape={true}
      >
        <div className="modal-content">
          <p>This is a {modalSize} modal with custom content.</p>
          <p>You can put any React components here.</p>
          
          <div className="modal-actions">
            <Button variant="secondary" onClick={closeModal}>
              Cancel
            </Button>
            <Button variant="primary" onClick={closeModal}>
              Confirm
            </Button>
          </div>
        </div>
      </Modal>
    </div>
  );
}
```

---

## LoadingSpinner

A loading spinner component for indicating async operations.

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `size` | `'small' \| 'medium' \| 'large'` | ❌ | `'medium'` | Spinner size |
| `color` | `string` | ❌ | `'currentColor'` | Spinner color |
| `text` | `string` | ❌ | `undefined` | Loading text to display |
| `className` | `string` | ❌ | `''` | Additional CSS classes |

### Usage Example

```jsx
import React, { useState } from 'react';
import { LoadingSpinner } from './src/components/LoadingSpinner';
import { Button } from './src/components/Button';

function LoadingExample() {
  const [isLoading, setIsLoading] = useState(false);

  const simulateLoading = async () => {
    setIsLoading(true);
    await new Promise(resolve => setTimeout(resolve, 3000));
    setIsLoading(false);
  };

  return (
    <div className="loading-example">
      <Button onClick={simulateLoading} disabled={isLoading}>
        {isLoading ? 'Loading...' : 'Start Loading'}
      </Button>

      {isLoading && (
        <div className="loading-container">
          <LoadingSpinner 
            size="large" 
            color="#007bff"
            text="Processing your request..."
          />
        </div>
      )}
    </div>
  );
}
```

---

## Component Composition

### Building Complex UIs

Components can be composed together to create complex user interfaces:

```jsx
import React, { useState } from 'react';
import { MainComponent } from './src/components/MainComponent';
import { DataTable } from './src/components/DataTable';
import { FormField } from './src/components/FormField';
import { Button } from './src/components/Button';
import { Modal } from './src/components/Modal';
import { LoadingSpinner } from './src/components/LoadingSpinner';

function ComplexUI() {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  const [formData, setFormData] = useState({ name: '', email: '' });

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsLoading(true);
    
    try {
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 2000));
      console.log('Form submitted:', formData);
      setIsModalOpen(false);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="complex-ui">
      <MainComponent title="Complex UI Example">
        <div className="content-section">
          <h3>Data Table</h3>
          <DataTable
            data={[
              { id: 1, name: 'John Doe', email: 'john@example.com' },
              { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
            ]}
            columns={[
              { key: 'id', label: 'ID' },
              { key: 'name', label: 'Name' },
              { key: 'email', label: 'Email' }
            ]}
            onRowClick={(row) => console.log('Row clicked:', row)}
          />
        </div>

        <div className="content-section">
          <Button onClick={() => setIsModalOpen(true)}>
            Open Form Modal
          </Button>
        </div>
      </MainComponent>

      <Modal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        title="Add New User"
        size="medium"
      >
        <form onSubmit={handleSubmit} className="user-form">
          <FormField
            label="Name"
            name="name"
            value={formData.name}
            onChange={(value) => setFormData(prev => ({ ...prev, name: value }))}
            placeholder="Enter user name"
            required={true}
          />

          <FormField
            label="Email"
            name="email"
            type="email"
            value={formData.email}
            onChange={(value) => setFormData(prev => ({ ...prev, email: value }))}
            placeholder="Enter user email"
            required={true}
          />

          <div className="form-actions">
            <Button 
              type="submit" 
              disabled={isLoading}
              className="submit-button"
            >
              {isLoading ? (
                <>
                  <LoadingSpinner size="small" />
                  Saving...
                </>
              ) : (
                'Save User'
              )}
            </Button>
            
            <Button 
              variant="secondary" 
              onClick={() => setIsModalOpen(false)}
              disabled={isLoading}
            >
              Cancel
            </Button>
          </div>
        </form>
      </Modal>
    </div>
  );
}
```

---

## Styling and Theming

### CSS Custom Properties

Components use CSS custom properties for theming:

```css
:root {
  /* Colors */
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
  --danger-color: #dc3545;
  --warning-color: #ffc107;
  --info-color: #17a2b8;
  
  /* Typography */
  --font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-size-small: 0.875rem;
  --font-size-medium: 1rem;
  --font-size-large: 1.25rem;
  
  /* Spacing */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 3rem;
  
  /* Border radius */
  --border-radius-sm: 0.25rem;
  --border-radius-md: 0.5rem;
  --border-radius-lg: 0.75rem;
  
  /* Shadows */
  --shadow-sm: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
  --shadow-md: 0 0.5rem 1rem rgba(0, 0, 0, 0.15);
  --shadow-lg: 0 1rem 3rem rgba(0, 0, 0, 0.175);
}
```

### Custom Theme Override

```css
/* Dark theme */
[data-theme="dark"] {
  --primary-color: #0d6efd;
  --secondary-color: #6c757d;
  --background-color: #212529;
  --text-color: #f8f9fa;
  --border-color: #495057;
}

/* Custom component overrides */
.custom-theme .main-component {
  --primary-color: #e91e63;
  --border-radius: 20px;
  --shadow: 0 8px 32px rgba(233, 30, 99, 0.3);
}
```

---

## Accessibility

### ARIA Labels and Roles

All components include proper ARIA attributes:

```jsx
// Example of accessible button
<Button
  aria-label="Close modal dialog"
  aria-describedby="modal-description"
  role="button"
  tabIndex={0}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleClick();
    }
  }}
>
  Close
</Button>
```

### Keyboard Navigation

Components support full keyboard navigation:

- **Tab**: Navigate between interactive elements
- **Enter/Space**: Activate buttons and links
- **Escape**: Close modals and dialogs
- **Arrow keys**: Navigate tables and lists

### Screen Reader Support

- Semantic HTML structure
- Proper heading hierarchy
- Descriptive alt text for images
- ARIA live regions for dynamic content
- Focus management for modals and dialogs

---

## Testing Components

### Component Testing Example

```jsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { MainComponent } from './src/components/MainComponent';

describe('MainComponent', () => {
  test('renders with title', () => {
    render(<MainComponent title="Test Title" />);
    expect(screen.getByText('Test Title')).toBeInTheDocument();
  });

  test('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<MainComponent title="Test" onClick={handleClick} />);
    
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  test('is disabled when disabled prop is true', () => {
    render(<MainComponent title="Test" disabled={true} />);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});
```

### Integration Testing

```jsx
import React from 'react';
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { ComplexUI } from './ComplexUI';

describe('ComplexUI Integration', () => {
  test('can open modal and submit form', async () => {
    render(<ComplexUI />);
    
    // Open modal
    fireEvent.click(screen.getByText('Open Form Modal'));
    expect(screen.getByText('Add New User')).toBeInTheDocument();
    
    // Fill form
    fireEvent.change(screen.getByPlaceholderText('Enter user name'), {
      target: { value: 'John Doe' }
    });
    
    fireEvent.change(screen.getByPlaceholderText('Enter user email'), {
      target: { value: 'john@example.com' }
    });
    
    // Submit form
    fireEvent.click(screen.getByText('Save User'));
    
    // Wait for loading to complete
    await waitFor(() => {
      expect(screen.queryByText('Saving...')).not.toBeInTheDocument();
    });
    
    // Modal should be closed
    expect(screen.queryByText('Add New User')).not.toBeInTheDocument();
  });
});
```

This comprehensive components documentation provides everything needed to understand and use all the React components in the project effectively.