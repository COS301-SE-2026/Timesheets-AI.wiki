# Loader Component

## Purpose

Displays loading states while asynchronous operations are running.

Used to improve user experience during API calls, page loading, or data fetching.

---

## Basic Usage

```html
<app-loader></app-loader>
```

---

## Sizes

### Small Loader

```html
<app-loader size="small"></app-loader>
```

### Medium Loader

```html
<app-loader size="medium"></app-loader>
```

### Large Loader

```html
<app-loader size="large"></app-loader>
```

---

## Conditional Loading Example

```html
@if (loading) {
  <app-loader size="large"></app-loader>
}
```

---

## Common Use Cases

- Authentication requests
- Dashboard data fetching
- Reports and analytics loading
- Page transitions

---

## Features

- Multiple size variants
- Lightweight reusable component
- Simple conditional rendering
- Consistent loading experience