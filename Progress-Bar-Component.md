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