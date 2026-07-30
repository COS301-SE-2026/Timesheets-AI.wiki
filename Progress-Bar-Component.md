# Progress Bar Component

## Purpose

Displays task or project completion progress visually.

Used in dashboards, analytics, project tracking, and productivity summaries.

---

## Basic Usage

```html
<app-progress-bar [progress]="75"></app-progress-bar>
```

---

## Example Inside a Card

```html
<div class="project-card">

  <h3>Website Tracker</h3>

  <app-progress-bar [progress]="40"></app-progress-bar>

</div>
```

---

## Common Use Cases

- Project completion tracking
- Task progress indicators
- Productivity goals
- Analytics summaries

---

## Features

- Dynamic progress updates
- Simple percentage binding
- Reusable across multiple pages
- Clean visual feedback for users


## Best Practices

- Keep progress values between 0 and 100.
- Use clear labels so users understand what the progress represents.
- Update the progress value dynamically as project data changes.
- Use the component consistently across the application for a unified user experience.