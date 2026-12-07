# slidev-addon-switch

Step-by-step element switcher on clicks for [Slidev](https://sli.dev).

Replaces elements in place on sequential or explicit clicks without layout shifts or absolute positioning hacks. Instant switch by default, with optional crossfade, automatic nested `v-click` detection, parallel switches, and conflict validation.

## Installation

```bash
npm install -D slidev-addon-switch
```

Add it to your `slides.md` frontmatter:

```yaml
---
addons:
  - slidev-addon-switch
---
```

## Usage

### 1. Markdown syntax (`:::switch` with `===`)

```md
:::switch
### Step 1: Monolith
Initial application structure.
===
### Step 2: Extract Auth
Nested clicks work automatically:
- <span v-click>Extract auth service</span>
- <span v-click>Connect database</span>
===
### Step 3: Complete
Full microservice architecture.
:::
```

### 2. Vue component syntax (`<SlideSwitch>` or `<slide-switch>`)

```html
<slide-switch>
  <img src="/arch-1.png" alt="v1" />
  <div :during="3">
    <p v-click>Detail 1</p>
    <p v-click>Detail 2</p>
  </div>
  <img src="/arch-3.png" alt="v3" />
</slide-switch>
```

### 3. Explicit click numbers, ranges, and step duration

In `:::switch` delimiters (`===`) or on `<slide-switch>` step elements:

- `=== 3` / `<div at="3">` — show starting at click `3` (until the next step)
- `=== 3-5` / `<div at="3-5">` — show strictly on clicks `3`, `4`, `5` (also supports lists like `=== 0, 3-5`)
- `=== ~3` or `=== during=3` / `<div :during="3">` — hold the step for `3` clicks
- `=== 3 ~2` — start at click `3` and hold for at least `2` clicks

```md
:::switch
Initial state (click 0)
=== 1-2
Visible on clicks 1 and 2
=== 3
Visible from click 3 until click 5
=== 5 ~2
Starts at click 5 and lasts 2 clicks (5 and 6)
:::
```

If step click ranges overlap (e.g. `=== 2-4` followed by `=== 3-5`), an inline error banner is shown directly on the slide without crashing or reloading Slidev.

### 4. Parallel switches

Set an absolute starting click (`at="1"`) to run multiple switches in parallel on the same slide:

```md
:::switch at="1"
Left: step 0
===
Left: click 1
===
Left: click 2
:::

:::switch at="1"
Right: step 0
===
Right: click 1 (syncs with Left!)
===
Right: click 2 (syncs with Left!)
:::
```

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `at` | `number \| string` | `'+1'` | Start click (`'+1'` relative, `'1'` absolute for parallel switches) |
| `fade` | `boolean` | `false` | Enable smooth crossfade transition (`250ms`) |
| `duration` | `number \| string` | `0` | Custom transition duration in ms (`0` = instant) |
| `exportStep` | `'last' \| 'first'` | `'last'` | Step to show when exporting to PDF without clicks |
| `autoHeight` | `boolean` | `false` | Shrink height to current step instead of largest |
| `steps` | `Array<number \| string>` | `undefined` | Optional explicit durations or `at` ranges per step (e.g. `[1, 3, 1]` or `['0', '1-2', '3']`) |

### Transition examples

```md
:::switch fade
Step 1
===
Step 2 (250ms crossfade)
:::
```

```html
<slide-switch :duration="400">
  <div>Step 1</div>
  <div>Step 2 (400ms crossfade)</div>
</slide-switch>
```
