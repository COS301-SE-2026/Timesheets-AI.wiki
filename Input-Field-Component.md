### Purpose

Reusable labelled input component with validation and error support.

### Basic Usage

```html
<app-input-field
  label="Project Name"
  placeholder="Enter project name">
</app-input-field>
```

### With Validation Error

```html
<app-input-field
  label="Hours"
  placeholder="Enter hours"
  [error]="'Invalid value'">
</app-input-field>
```

---