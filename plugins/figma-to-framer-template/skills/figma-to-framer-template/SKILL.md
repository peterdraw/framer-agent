---
name: figma-to-framer-template
description: Build an agent-ready Framer template from a Figma design: audit Figma, create styles and components, assemble pages per breakpoint, compare against Figma, then hand off to framer-agent-template.
---

# Figma design to Framer template

Goal: turn a Figma website design into a Framer template that matches the design and is already built the way an Agent Template needs (styles that mirror Figma, components, consistent spacing, layout templates). When the build is done, continue with the `framer-agent-template` workflow so the result ships with a Design System page and a `design-system` skill.

Requirements:
- Official Figma MCP server connected (read tools such as `get_metadata`, `get_design_context`, `get_variable_defs`, `get_screenshot`; call `create_session` first if the server asks for it).
- Official Framer MCP server connected (`open_project`, `exec`, `read_docs`).
- A Figma file or frame link, and a Framer project to build into. If no Framer project is given and the Framer MCP offers `create_project`, create one named after the template; otherwise ask for a blank project link. This is the only thing worth asking up front.

Talk to the user in the language they write in (Peterdraw: usually Indonesian). Never use em dashes in messages; use commas or parentheses.

Run end to end without stopping to ask. Decide open questions from the Figma data, record each in an Assumptions log, and report it at the end. Stop only if an MCP is missing, a link cannot be opened, or the user asked for review mode ("tanya dulu", "review mode"); in review mode, send the readiness report and Assumptions log after step 1 and wait.

Never invent Framer API calls. Before creating styles, components, breakpoints, layout templates or CMS collections for the first time in a session, read the relevant Framer docs with `read_docs` (start from README.md) and follow them.

## 1. Read and audit the Figma file
- `get_metadata` on the file or page: list pages and top-level frames. Identify website pages and their breakpoint frames by name and width (around 1440 or 1200 Desktop, 810 to 1024 Tablet, 390 or less Phone). Pair frames of the same page across breakpoints.
- `get_variable_defs` and styles: color variables or styles (with modes if any), text styles, effect styles, spacing or radius variables. Record the full group path of every style (for example `Desktop/Heading/H1`, `Mobile/Body Text/Body M`, `Primary/500`) and its exact values (family, weight, size, line height, letter spacing, case, decoration).
- Detect breakpoint groups in text styles: top-level groups named like Desktop, Tablet, Mobile, Phone, or styles with a breakpoint prefix or suffix. Pair styles across those groups by the rest of the path (`Desktop/Heading/H1` with `Mobile/Heading/H1`).
- Components and component sets: names, variants, properties.
- `get_screenshot` of every page frame at every breakpoint; keep them as the visual reference.
- `get_design_context` per top-level section of each Desktop page: layout (auto layout direction, gap, padding, alignment, sizing), fills, text styles used, component instances, images.

Readiness check. Score each item ok / partial / missing, with examples:
- Colors as variables or styles (not raw hex on layers)
- Typography as text styles
- Repeated elements as components with variants (buttons, cards, nav, footer, headers)
- Auto layout on sections and containers (not absolute positioning)
- Breakpoint frames per page (Desktop required; Tablet and Phone preferred)
- Consistent section spacing and container width
- Final images (not placeholders), fonts available on Google Fonts or supplied as files
- Clear layer names for sections

Do not stop on partial or missing items; plan around them and log the decision:
- Raw colors: cluster them into a palette (merge near-duplicates within a small delta) and treat each cluster as a style.
- Missing text styles: cluster text by family, size, weight, line height.
- Missing components: treat any element repeated 2 or more times with the same structure as a component.
- No auto layout: infer stacks from positions (consistent gaps, alignment) when rebuilding.
- Missing Tablet or Phone frames: derive them in step 5 from the Desktop structure using standard rules.
- Missing fonts: use the closest Google Font for the build and flag it for the designer to upload.

Send one short progress message (not a question): pages and breakpoints found, readiness score, main assumptions, "continuing".

## 2. Classify and plan
- Template type (single page, multi-page, CMS-driven) and category (SaaS, agency, portfolio, shop, wellness, event, personal).
- Page list with routes. Which pages share a layout (navbar, footer): these become layout templates (for example Main for home, Inner for the rest; decide by comparing navbar and footer variants across pages).
- Header pattern on inner pages and section heading pattern, to become components.
- Spacing pattern between sections (one-sided or symmetric, exact values) and container rules (max width, side padding per breakpoint). Standardize on the majority value when Figma is inconsistent; log it.
- CMS candidates: repeated cards that represent content lists (blog posts, products, case studies, team, jobs) with a detail page design.

## 3. Foundations in Framer
- `open_project` on the Framer project.

Follow the Figma file's styles exactly: same names, same groups, same values. Do not rename to generic role names and do not invent styles Figma does not have. Only fall back to role names (Text Primary, Surface, Heading 1, Body...) when Figma has no styles and you clustered raw values in step 1.

**Asset grouping.** Organize Framer assets by type, each mirroring Figma's group structure as folders (read the Framer docs for how style folders are named, usually a `/` path in the style name):
- Colors: one color style per Figma color variable or style, in the same groups (for example `Primary/500`, `Neutral/100`). Include dark mode values if Figma has modes.
- Text styles: see below.
- Effects: shadows, blurs and other Figma effect styles, grouped the same way, using whatever reusable effect or style feature Framer offers (check the docs). If Framer has no reusable equivalent, apply the effect values consistently on the components that use them and list the effect styles in the Design System page.

**Text styles with breakpoints.** One Framer text style per text role, not one per breakpoint:
- Name it with the Figma path minus the breakpoint group: `Desktop/Heading/H1` and `Mobile/Heading/H1` become one style `Heading/H1`.
- The Desktop values are the base. Add Framer text style breakpoints for the other sizes: Tablet values at the Tablet width if Figma has a Tablet group, Mobile values at the Phone width. Read the Framer docs for how text style breakpoints are set.
- Copy every value exactly per breakpoint: family, weight, size, line height (Figma `48/120` means 48px size, 120% line height), letter spacing, paragraph spacing, case, decoration.
- If a style exists in only one breakpoint group, create it as a single style without breakpoints and log it.
- Tags: headings (H1 to H6 in Figma naming) get the matching h1 to h6 tag; Body, Label, Caption and similar get p.
- Never create separate Desktop and Mobile styles in Framer.

- Link styles for text links on light and dark backgrounds.
- Fonts: set the Figma fonts if available in Framer; otherwise the closest Google Font, logged.
- Images, see the Images section below.

## Images
- **Resolution**: export every raster image from Figma at least 1.5x its largest displayed size across all breakpoints (prefer 2x). Use the Figma MCP export or download tools with a scale of 2 (minimum 1.5). If the source image in Figma is smaller than 1.5x its displayed size, export at the source size and flag it in the report instead of upscaling.
- **Vectors**: icons, illustrations and logos that are vectors in Figma export as SVG.
- **Logos**: in a logo row, client logo grid or "trusted by" section, export each logo as its own image (one file per logo), never the whole row as one image. Place them as separate image layers inside a stack or grid so they reflow per breakpoint, and keep their original order.
- **Alt text**: every image gets a descriptive alt text of 5 to 10 words describing what the photo actually shows (subject, action, setting), for example "Woman stretching on a yoga mat at sunrise". Look at the image (screenshot) to write it; never use file names, "image" or "photo of". Logos use the company name plus "logo" (for example "Acme logo"). Purely decorative shapes may use empty alt text; log which ones.
- If assets cannot be transferred automatically, use the closest available placeholder, list every missing asset with its Figma node, and continue.

## 4. Components
Build in this order, each from its Figma component (variants, properties, auto layout values, styles):
1. Atoms: buttons (all variants), labels or tags, form inputs, icons if needed.
2. Navigation: navbar (with Phone menu variant), footer.
3. Header components: Page Header for inner pages, Section Heading for section title blocks.
4. Cards and repeated blocks: feature, pricing, testimonial, team, blog or product card, FAQ item, CTA band.

Rules:
- Use color, text and effect styles only, never raw values.
- Every content piece is a variable (text, image, link) so instances can be filled.
- Breakpoint variants (Desktop, Tablet, Phone) for components that change across breakpoints, using the Figma breakpoint frames when present.
- Set text alignment explicitly on every text node.
- Never separate two columns with a large fixed gap; use space-between with a max width on the secondary column and a min width at least the width of its fixed children. `space-between` ignores `gap`; variants that need a gap use distribution start.
- Stress test each component with longer and shorter content at every breakpoint before using it in pages.
- Compare each component with its Figma screenshot; fix visible differences in spacing, size, radius, color and type.

## 5. Pages
- Create layout templates for the shared navbar and footer, and assign them to pages.
- Build each page section by section from `get_design_context`, top to bottom:
  - Section frame (full width, fill from the matching color style) containing a Container (max width and side padding from step 2).
  - Insert components wherever Figma uses an instance or a repeated pattern; never rebuild a component from frames.
  - Apply the standardized spacing pattern.
  - Inner pages start with the Page Header component.
- Breakpoints:
  - If Figma has Tablet and Phone frames, apply their layout as breakpoint overrides (direction, gaps, paddings, sizes, hidden elements, component variants).
  - If not, derive them: side padding about 32px on Tablet and 16 to 20px on Phone; multi-column rows become 2 columns on Tablet and 1 on Phone; horizontal hero or header layouts stack on Phone; reduce section spacing by roughly a third on Tablet and half on Phone; switch component variants to Tablet or Phone. Log that these were derived.
- CMS: for each CMS candidate, create the collection with fields matching the card and detail design, fill it with the Figma content, bind a collection list of the card component, and build the detail page.
- 404 page if Figma has one; otherwise a simple one from the Page Header and a button.

## 6. Visual check against Figma
For every page and breakpoint, screenshot the Framer page section by section and compare with the Figma screenshot of the same section. Check: overall layout, spacing and alignment, type sizes and styles (including the Mobile sizes from text style breakpoints), colors, image sharpness and crops, logos as separate images, alt text present on every image, component variants, nothing overflowing or clipped. Fix differences and re-check until each section matches closely. Accept only differences caused by logged assumptions (missing fonts, missing assets, derived breakpoints).

## 7. Hand off to framer-agent-template
Continue with the `framer-agent-template` workflow on the same Framer project (load that skill if available; otherwise follow these steps): audit (most checks should already pass), build the Design System design page, write the `design-system` SkillNode, and run the agent tests. Reuse the Assumptions log from this build rather than re-deciding. Keep the style names, groups and breakpoints that came from Figma; do not rename them to generic role names during that workflow. In the design-system skill, describe each style's role next to its Figma name (for example "Heading/H1: page title").

## 8. Report
Send the designer:
- Figma readiness score and what to improve in future Figma files.
- Assumptions log (decision, evidence, how to change it).
- What was built: styles, components, pages, layout templates, CMS.
- Manual items left: custom font upload, missing assets (with Figma node names), animations and interactions, hover effects, any section that still differs from Figma, final visual review, walkthrough video, submission.
- Screenshots of key pages at Desktop and Phone.

## What to leave to the designer
Animations, scroll and appear effects, complex interactions, custom code components, final polish, and publishing. Never publish.

## Framer MCP API notes
- `tree.insert(type, id, { parent, index, ...attrs })`; the id may be renamed, read `renamedIds`.
- Component instance: `tree.insert("ComponentInstanceNode", id, { parent, index, component: <componentId>, width: "1fr", height: "auto", position: "relative", "$control__variant": <variantId>, "$control__<varId>": value })`.
- Image controls take `"data:framer/asset-reference,<asset>?width=..&height=.."` strings.
- Replica nodes use compound ids `${replicaOrVariantId}${nodeId}`; patch those for breakpoint or variant overrides.
- `tree.move(id, parentId, index)`; `tree.duplicate(sourceId, newId, attrs)` places the copy next to the source; `tree.replaceText(id, search, replacement)`; `tree.remove(id)`; `tree.screenshot(id)`; `tree.walk(rootId, fn)`; `tree.createComponentFromFrame` exists.
- A thrown error rolls back the whole program; keep programs small and verify with screenshots.
