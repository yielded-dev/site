# Choose a UI library

- Match the requested capability to the table below, then inspect existing dependencies and architecture.
- If the user names a library, evaluate that library first and explain any material mismatch before suggesting a replacement.
- Keep adequate installed dependencies; install or migrate only within the requested scope.
- Default to Effect Atom for shared React state, queries, and mutations while preserving an existing app's state architecture unless migration is requested. For themes, see [themes](themes.md).

## Curated choices

These are Dev Kit defaults, secondary to the user's tools and repository conventions. Check current official docs before adopting a dependency.

| Capability | Default |
| --- | --- |
| Accessible unstyled dialogs, menus, selects, and popovers | [Base UI](https://base-ui.com) |
| Command menus | [cmdk](https://cmdk.paco.me) |
| Toasts | [Sonner](https://sonner.emilkowal.ski) |
| One-time password inputs | [input-otp](https://input-otp.rodz.dev) |
| Interactive control panels | [Leva](https://github.com/pmndrs/leva); consider [dialkit](https://joshpuckett.me/dialkit) for motion tuning |
| Springs, layout animation, exit animation, and gestures | [Motion](https://motion.dev); use CSS for simple transitions |
| Animated numbers | [NumberFlow](https://number-flow.barvian.me) |
| Animated text | [torph](https://torph.lochie.me/) |
| 3D globes | [Cobe](https://cobe.vercel.app) |
| Generated SVG or social images | [Satori](https://github.com/vercel/satori) |
| Syntax highlighting | [Shiki](https://shiki.style) |
| Streaming charts | [Liveline](https://github.com/benjitaylor/liveline) |
| General dashboard charts | [Recharts](https://recharts.org) |
| Drag and drop | [dnd kit](https://dndkit.com) |
| Long-list virtualization | [Virtuoso](https://virtuoso.dev) |
| Shared React state, server queries, mutations, and workflows | Effect Atom; consult the installed Effect documentation and [effect](../../effect/SKILL.md) skill when available |
| Conditional class names | [clsx](https://github.com/lukeed/clsx) |
| Typed component style variants | [CVA](https://cva.style) |

For capabilities outside this list, state that the recommendation is outside the curated defaults and verify fit from current primary sources.
