# Dropdown Component

## Purpose

Reusable dropdown/select component used throughout Momently for filters, sorting, and option selection.

Supports dynamic option lists and consistent styling across the application.

---

## Basic Usage

```html
<app-dropdown
  [options]="['This Week', 'Last Week', 'This Month']">
</app-dropdown>
```

---

## Filter Example

```html
<app-dropdown
  [options]="['All', 'Active', 'Completed']">
</app-dropdown>
```

---

## Common Use Cases

- Dashboard filters
- Time range selection
- Status filtering
- Sorting controls
- Form selections

---

## Features

- Reusable across pages
- Dynamic option binding
- Consistent UI styling
- Easy integration into forms