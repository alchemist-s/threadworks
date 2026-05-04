# Project Decisions

> Living document. Records the why behind choices so future contributors
> (and future-me) don't have to re-derive them. Update as decisions evolve;
> don't delete history — strike through and annotate.

## Project identity

**Name:** threadworks

**One-liner:** WebGPU components you copy into your project.

**Pitch:** shadcn/ui, but for the GPU. A registry of high-quality, copy-paste
WebGPU components — particle systems, instanced renderers, compute primitives,
SDF shapes, post-processing chains — that you own and can modify directly in
your codebase. No framework lock-in. No black-box scene graph. Just primitives.

**Name origin:** Triple pun — textile threads (the weaving metaphor that
adjacent libraries like Use.GPU lean on), GPU threads (the hardware unit of
parallel execution), and "threadworks" as in fireworks (the
generative-art/visual-effects energy). The "-works" suffix evokes ironworks /
brickworks — places where things get made.

**Why this exists:** Several attempts at a "React for WebGPU" exist (Use.GPU,
React Three Fiber's WebGPU backend, Motion GPU, TypeGPU) but none have
broken through the way R3F broke through for Three.js. Each makes
different scope bets that leave room. The bet here is that the project that
wins won't be a framework at all — it'll be a curated registry of primitives
people own outright, in the shadcn pattern, because GPU performance is
workload-specific in a way that black-box components fight against.

## Scope (v1)

### What's in

A registry of ten WebGPU components, distributed via copy-paste (probably a
CLI, possibly via shadcn's open-sourced registry infrastructure). Each
component is one TS file + one WGSL file, both readable in a single sitting
(<200 lines each). Components compose with each other but don't depend on a
shared scene graph or runtime.

### What's explicitly out (for v1)

- Scene graph
- 3D mesh + orbit camera (deliberately staying off Three.js's hill until 2D/compute is rock-solid)
- SDF text (font atlas pipeline is a rabbit hole; v1.5)
- GPU sort (gnarly enough to deserve a focused release)
- Picking / hit testing (depends on how scatter and graph end up structured)
- Image processing chain (overlaps with post chain; separate track later)
- Fluid sim, reaction-diffusion, boids — these are *demos built from* the
  primitives, not primitives themselves. They live in the examples gallery.

### The first ten components

In rough build order (later items depend on earlier):

1. **`<Canvas>` harness** — adapter/device init, resize, frame loop, device-lost recovery. Foundational.
2. **Instanced quads** — per-instance position/size/rotation/color/uv-rect. The 2D bedrock.
3. **Render target + ping-pong** — draw-to-texture with double-buffered swap. Unlocks post, iterative compute, trails.
4. **GPU particle system** — compute updates positions/velocities/lifetimes; instanced quads render them. Canonical "WebGPU is doing real work" demo.
5. **Scatter plot** — millions of points, pan/zoom, colormap, picking, axes. Killer data-viz demo.
6. **Force-directed graph** — nodes + edges, GPU layout via velocity verlet, hover/select. Killer compute+render demo.
7. **GPU reduce / scan** — parallel sum, min, max, prefix sum. Substrate for histograms, autoscaling, normalization, sorting.
8. **Spatial hash grid** — bucket items into cells in compute; O(n) nearest-neighbor and collision queries.
9. **SDF shapes** — circles, rounded rects, polygons, lines. Crisp at any zoom, free AA. The vector-graphics primitive.
10. **Post chain** — composable fullscreen passes (blur, bloom, tone map, vignette, FXAA, threshold).

Coverage check: 3 "wow" demos (4, 5, 6), 4 primitives (1, 2, 3, 7), 3 middle pieces (8, 9, 10). Mix of pure-render, pure-compute, and hybrid.

## Tech choices

| Choice | Decision | Why |
|---|---|---|
| Language | TypeScript, strict mode | User is advanced TS; type safety bridges WGSL ↔ TS |
| Runtime/PM | **Bun** | Solo dev, small greenfield monorepo, ship-fast priority. Bun's speed + unified toolchain (runtime, test, bundler) wins here over pnpm's slight monorepo-polish edge. Reversible later. |
| Repo shape | Monorepo from day one | Library + playground app + future docs site. Retrofitting later is annoying. |
| Library build | tsdown (preferred) or tsup | Modern, fast TS-library builders. Library is published as ESM with TS source for shadcn-style registry. |
| Demo app | Vite + vanilla TS | Library is framework-agnostic; demo app should be too. Framework-specific demos can come later. |
| Docs site | **Deferred** | Premature for v0. Astro Starlight when it's time. |
| License | MIT | Maximum adoption; no GPL friction |
| TypeGPU integration | **No, for v1** | Pure WebGPU + hand-written types. More learning value, no lock-in to a fast-moving dep. TypeGPU-flavored variant possible later. |
| WebGL2 fallback | **No** | Massive engineering cost for ~5–15% of audience. Document the support floor instead. |
| Target environment | Modern browsers with WebGPU (Chromium, Firefox 147+, Safari iOS 26+/macOS Tahoe 26+) | WebGPU crossed Baseline in Jan 2026 |

## Repo layout

```
threadworks/
  packages/
    threadworks/        # the library (published to npm as threadworks)
      src/
      package.json
      tsconfig.json
  apps/
    playground/         # Vite demo app for development + showcase
  docs/
    decisions.md        # this file
  README.md
  package.json          # root, private, workspaces
  tsconfig.base.json
  .gitignore
```

## Distribution model

The shadcn pattern: components are not installed via npm in the traditional
sense. A CLI (or `npx`/`bunx` script) copies the component files into the
consumer's project, where they own and modify them. The npm package itself
mostly hosts the registry index and the CLI.

**Open question for phase 1:** use shadcn's open-sourced registry
infrastructure (which now supports custom registries), build our own minimal
CLI, or ship a `bunx threadworks add <component>` script that pulls from the
GitHub repo. Decide before writing the first component.

## Learning approach

The user is:
- Never written a shader before — go slow on shaders, explain GPU concepts from first principles
- Advanced TypeScript — skip type-level explanations, lean on TS for teaching
- Ship-fast oriented — Claude writes scaffolding, user writes the parts where understanding actually matters (mostly the shaders themselves and bind-group plumbing)

**Concrete teaching protocol:**
- Boilerplate gets written and briefly explained inline; user skims, doesn't memorize
- 2–4 stop points per session for either deep explanation or user-writes-it
- Don't optimize prematurely; v1 ships, v1.1 hardens
- For rabbit holes (bind group layout grammar, full WGSL type system), give the 20% covering 80% of cases plus a spec link
- A 30-minute "shader mental model" detour before the first WGSL is written, so syntax isn't cargo-culted

## Phase plan

- **Phase 0:** Repo scaffolding, monorepo setup, tsconfig, gitignore, initial commit. *In progress.*
- **Phase 1:** Registry pattern — how components are physically distributed. CLI vs shadcn-registry vs script. File conventions.
- **Phase 2:** `<Canvas>` harness. Adapter/device lifecycle, swap chain, HiDPI, device-lost recovery. Full frame lifecycle understood by end.
- **Phase 3:** Shader mental model detour, then instanced quads. First WGSL. Vertex vs storage buffers, bind group layouts, why instancing is fast. ~2 sessions.
- **Phase 4+:** Remaining components in dependency order.

## Identity / housekeeping

- **npm package:** `threadworks` — *reserved* (placeholder published; needs republish with proper content for v0).
  - `threadworks-placeholder` was published by accident; can be unpublished within 72h via `npm unpublish threadworks-placeholder --force`.
- **GitHub:** `threadworks` org name was taken. Project lives under user's personal account for now; name-release request to GitHub support filed in parallel as a no-cost upside.
- **Domain:** `threadworks.dev` — to verify on a registrar. Fallbacks: `.io`, `.app`, `.org`.

## Decisions deliberately *not* made yet

- Exact CLI design (deferred to phase 1)
- Versioning strategy (deferred until something exists to version)
- Contribution model / governance (premature; revisit at first contributor interest)
- Sponsorship / funding model (premature)
- React/Vue/Svelte adapter packages (post-v1; the registry components are framework-agnostic by design)

## Inspiration / lineage / things to learn from

- **shadcn/ui** — the distribution pattern itself
- **Use.GPU** by Steven Wittens — the most serious "React for WebGPU" attempt; read Acko.net posts before designing the reconciler-equivalent (if we ever build one)
- **TypeGPU** (Software Mansion) — already solves the WGSL/TS type bridge well; possible future integration
- **R3F** — what to learn from (pragmatism, momentum, gallery-driven adoption); what to avoid (scene-graph lock-in)
- **regl** — cautionary tale: respected, beautifully designed, never quite broke through. Solo-maintainer ceiling is real.
