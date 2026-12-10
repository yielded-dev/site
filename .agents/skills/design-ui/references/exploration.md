# Explore UI alternatives

Build distinct responses to the brief and keep exploration separate from production until the user chooses or delegates the choice.

## Alternatives

1. Map the component's job, surrounding UI, existing tokens, and key interaction states.
2. Pick a small set of directions differing in layout, density, hierarchy, or interaction (three is a useful starting point, not a quota) and name what each direction explores.
3. Build in an isolated route or page inside the project (or a standalone artifact when there is no project), using working interactions, realistic content, and identical surrounding context.
4. Run every alternative, check interactions and console output, and capture visual evidence when tools allow.
5. Present the picker with short tradeoffs for each direction; leave selection to the user unless they asked you to choose.

## Comparison control

- **Layout and accessibility**: Keep the selector compact, keyboard-accessible, and clear of the UI under review. Render one alternative at full size unless side-by-side comparison better fits the brief, and expose the active state to sighted and assistive users.
- **Controls and shortcuts**: Provide buttons with descriptive labels and visible focus, plus optional number or arrow shortcuts. Ignore shortcuts while editing an input or holding a modifier.
- **State and switching**: Persist selection across reloads with a validated URL parameter when helpful, falling back to a valid option on missing or invalid values. Switch immediately without transitions that obscure differences.
- **Replay and reset**: Add replay only for motion that needs it. Decide whether switching resets interaction state (use a keyed remount when reset is intended), match the project's look, and never cover the behavior under evaluation.

## Promote a selection

- Integrate the chosen design using the repository's component, state, and style ownership. Replace simplified prototype data or lifecycle handling with production equivalents and verify in the real destination.
- Remove temporary alternatives and the picker after integration unless the user asks to keep them. For another round, retain useful scaffolding and vary the chosen direction per the new brief.
