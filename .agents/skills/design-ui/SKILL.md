---
name: design-ui
description: Build or refine web UI, explore design alternatives, or choose UI libraries and theme handling.
license: MIT
metadata:
  source: "https://github.com/danieljvdm/dev-kit/tree/2bda762e1573fbfdaf5c5aa6c06abe952d812a0b/skills/design-ui"
  source_commit: "2bda762e1573fbfdaf5c5aa6c06abe952d812a0b"
  source_skill: "design-ui"
---

# Design web UI

Follow the brief and the product's design language. Implement requested changes; keep reviews read-only unless asked to implement.

Read only the references the task needs:

- Control behavior, focus, feedback, and content states: [components](references/components.md).
- Typography, hierarchy, depth, or Apple-inspired materials: [appearance](references/appearance.md).
- Design alternatives or a visual comparison picker: [exploration](references/exploration.md).
- Library selection: [libraries](references/libraries.md).
- Theme switching, persistence, first paint, or hydration: [themes](references/themes.md).

## Working rules

- Reuse existing tokens and adequate dependencies; library selection and multi-prototype exploration are optional, not prerequisites for component polish.
- For detailed motion work, use `animate` when available, or consult the installed animation library and [Emil's motion guidance](https://emilkowal.ski/ui/you-dont-need-animations).
- Verify interactions in context with realistic content, keyboard input, and relevant viewports.
- Preserve deliberate product choices and report anything left unverified.

Attribution is in [NOTICE](NOTICE); terms are in [LICENSE](LICENSE).
