Purpose
Reusable button used for actions and form submissions.

### Basic Usage

```html
<app-button variant="primary">
  Save Changes
</app-button>
```

### Variants

```html
<app-button variant="primary">
  Primary
</app-button>

<app-button variant="secondary">
  Secondary
</app-button>

<app-button variant="tertiary">
  Tertiary
</app-button>
```

### With Icon

```html
<app-button variant="primary">
  <span>+</span> Add Item
</app-button>
```

| Property | Type | Description |
|----------|------|-------------|
| variant | string | button style type |
| disabled | boolean | disables button |

Notes
Use primary for main actions
Avoid multiple primary buttons on one page

