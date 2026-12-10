# Component details

## Feedback and continuity

- **Buttons**: Give buttons distinct pressed and pending states. Tie availability to the action's actual lifecycle so decorative motion never adds latency. Press scale works well when it preserves text legibility and hit targets.
- **Toolbar tooltips**: Share a delay policy across related tooltips: delay initial discovery, then show adjacent tooltips promptly as the user explores. Keep hoverable surfaces reachable across small gaps and usable by keyboard.
- **Toasts and transient content**: Pause dismissal while the user interacts or the page is hidden. Keep readable order and stable pointer targets across repeated additions and dismissals.

## Defaults and API design

- **Simple APIs**: Pick useful defaults before adding options, and expose only variations backed by real product needs. Keep the public API simple without hiding ownership or introducing conflicting global state.
- **Realistic states**: Judge density, alignment, wrapping, and truncation with realistic content. Compare populated, empty, pending, error, and overflow states, and preserve focus and selection through updates.

## Evaluate

- Exercise the flow at normal speed before slow inspection, and compare it against the rest of the product.
- When two presentations are viable and exploration is requested, compare a small set of working prototypes with explicit tradeoffs instead of turning a small polish into a mandatory redesign.
