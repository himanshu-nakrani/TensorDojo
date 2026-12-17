# Content Directory

All lesson content for TensorDojo. **80 lessons across 10 tracks**, served
by the Vite + React routes in `src/App.tsx` (`/lessons/:slug`).

## Structure

```
content/
├── concepts/
│   └── graph.yaml       # Concept graph (used by /map): nodes + edges
└── lessons/
    └── <slug>/
        ├── meta.ts          # { slug, title, summary, minutes, order }
        ├── lesson.mdx       # MDX body — prose + KaTeX + <Callout>/<MathCode>/<Check>
        └── interactives.tsx # Registers Workbench items: { id, title, Component, ... }
```

Track grouping and reading order live in `lib/lessons-meta.ts` (`TRACKS`).
`readingOrder()` is `TRACKS.flatMap(t => t.slugs)`. That sequence is what
prev/next, the lesson index, and the "01/80" header use.

## Per-lesson files

### `meta.ts`

```ts
export const meta = {
  slug: 'softmax',
  title: 'Softmax: turning scores into a distribution',
  summary: 'Models emit raw numbers. A probability distribution needs ...',
  minutes: 8,
  order: 4,
} as const;
```

- `order` is informational. Do not treat it as the displayed lesson number,
  and do not renumber later lessons when you insert one. Put the slug in
  the right `TRACKS` entry instead.
- `minutes` is the reading-time estimate shown in the lesson header.

### `lesson.mdx`

Standard MDX. Import the components you use at the top:

```mdx
import { MathCode } from '@/components/lesson/MathCode';
import { Callout } from '@/components/lesson/Callout';
import { Check } from '@/components/lesson/Check';

## How aligned are two vectors?

Prose with inline KaTeX like $\mathbf{a} \cdot \mathbf{b}$ and display blocks:

$$
\mathbf{a} \cdot \mathbf{b} = \sum_i a_i b_i
$$

<MathCode
  math="\mathbf{a} \cdot \mathbf{b} = \sum_i a_i b_i"
  code={`def dot(a, b):
    return sum(x * y for x, y in zip(a, b))`}
  caption="The component form — the form you actually compute."
/>

<Callout title="What to watch for" targetInteractive="dot-product-explorer">
  Drag tip A toward B. Watch cos θ rise to 1; the dot product peaks
  when they're parallel.
</Callout>
```

- Math: `$inline$` and `$$display$$` (KaTeX via `remark-math` + `rehype-katex`).
- `<Callout targetInteractive="<id>">` ties prose to the Workbench item registered under that `id` in `interactives.tsx`. The id must match.
- `<MathCode math="..." code={\`...\`} caption="..." />` pairs a KaTeX expression with a code block.
- `<Check question=... options=... answer=... explanation=... />` is a local, non-blocking knowledge check. It does not leave the device.
- The closing "next lesson" sentence must name the next slug in `TRACKS`, not an older neighbor. The last lesson (`multimodal-transformers`) is the only one that closes the curriculum.

### `interactives.tsx`

```tsx
import type { InteractiveEntry } from '@/lib/lessons-meta';
import { DotProductExplorer } from '@/components/sim/DotProductExplorer';

export const interactives: readonly InteractiveEntry[] = [
  {
    id: 'dot-product-explorer',
    title: 'Dot Product Explorer',
    description: 'Drag two vectors; |a|, |b|, cos θ, a·b update live.',
    caption: 'A sign flip happens when the angle crosses 90°.',
    Component: DotProductExplorer,
  },
];
```

Each entry becomes a Workbench item on the lesson page. The `id` is what `<Callout targetInteractive>` references; the `title` and `description` are reader-facing.

## Sim components

The `Component` field points at a sim in `components/sim/`. Conventions:

- This is a Vite SPA. Do not add a `'use client'` directive.
- Wrap the figure in `<SimFrame title onReset?>` from `components/sim/primitives/`.
- Import math from `lib/math/`. Do not reimplement it inside the component.
- Visual primitives (`Slider`, `NumberInput`, `BarChart`, `Heatmap`, `VectorCanvas`, `LossLandscape`, `SimFrame`) live under `components/sim/primitives/`.

See `components/sim/README.md` for the sim authoring conventions.

## Concept graph

`concepts/graph.yaml` lists concept nodes and prerequisite edges. The `/map` route reads this file at build time. Each lesson is associated with one or more concept nodes.

## Registration

A new lesson is wired in three places, all keyed by the same slug:

- `lib/lessons-meta.ts` — meta import, `manifest` entry, and the `TRACKS` slot.
- `lib/lesson-manifest.ts` — interactives import and manifest entry.
- `lib/lessons.ts` — dynamic MDX loader.

`pnpm run validate:lessons` checks that every lesson directory has
`meta.ts`, `interactives.tsx`, and `lesson.mdx`, and that the three
registries name exactly those slugs.

## Validation

From the repo root:

```bash
pnpm run validate:lessons
pnpm --filter @workspace/tensor-dojo run test
pnpm --filter @workspace/tensor-dojo run typecheck
pnpm --filter @workspace/tensor-dojo run build
```

## Adding a new lesson

1. Create `content/lessons/<slug>/` with `meta.ts`, `interactives.tsx`, and `lesson.mdx`.
2. If the figure is new, add it under `components/sim/` and its math under `lib/math/` with a co-located test.
3. Register the slug in `lessons-meta.ts`, `lesson-manifest.ts`, and `lessons.ts`.
4. Slot the slug into the right track in `TRACKS`. That position is the reading order.
5. Add concept nodes and edges in `concepts/graph.yaml`.
6. Point the previous lesson's closing sentence at this one, and point this lesson at whoever is now next.
7. Run the validation commands above.

## Resources

- [Sim authoring conventions](../components/sim/README.md)
- [Tracks definition](../lib/lessons-meta.ts)
- [Curriculum overview](../../../../README.md)
