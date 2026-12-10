# Theme ownership

- **Inspect first**: Check existing theme storage, CSS selectors, document bootstrap, and SSR before adding a library; reuse what already fits.
- **Effect Atom and TanStack apps**: Keep the shared preference in the existing atom or settings service and let one document integration apply the resolved theme; avoid a duplicate state provider.
- **Saved vs. resolved state**: Separate saved preference (`light`, `dark`, `system`) from resolved color scheme so `system` continues tracking OS changes.
- **First paint and hydration**: Align first paint with hydration using project persistence and SSR conventions (pre-paint bootstrap for browser-only preferences; first-visit and system handling for server-readable ones). Verify reloads, navigation, and preference toggles.
- **`next-themes`**: Uses React and React DOM peer dependencies (not the Next.js runtime), making it an option rather than a blanket default. Verify how its provider and injected script fit the actual SSR setup instead of copying Next.js layout instructions into TanStack Start ([package metadata](https://github.com/pacocoursey/next-themes/blob/main/next-themes/package.json), [official usage guide](https://github.com/pacocoursey/next-themes)).
