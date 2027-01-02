# Flutter Interview Notes

Revision notes for Flutter internship interviews — widgets, state management, navigation and API basics, with the kind of examples you can explain from your own app.

## 1. What Flutter is
- Flutter is Google's UI toolkit for building apps for Android, iOS, web and desktop from one Dart codebase.
- It draws its own widgets instead of using native UI components, so the design looks consistent across platforms.
- Dart compiles ahead-of-time (AOT) for release builds, which is why Flutter apps feel fast; hot reload uses just-in-time (JIT) compilation during development.

## 2. Widgets: the core idea
- Everything on screen is a widget — text, buttons, layout, even padding.
- **StatelessWidget:** UI that does not change after it is built (a title, an icon). It only has a `build()` method.
- **StatefulWidget:** UI that changes over time (a counter, a form, a loading spinner). Its `State` object holds the changing data, and calling `setState()` rebuilds the widget.
- Interview tip: if the data comes from a parent and never changes inside the widget, keep it stateless.

## 3. Layout basics you must know
- `Row` and `Column` arrange children horizontally and vertically; `mainAxisAlignment` and `crossAxisAlignment` control spacing.
- `Expanded` and `Flexible` share leftover space inside a Row/Column — this is how responsive layouts avoid overflow errors.
- `Stack` layers widgets on top of each other (poster image with a play button on top).
- `ListView.builder` builds list items lazily as they scroll into view — always prefer it over a plain Column for long lists, because it only creates visible items.
- `MediaQuery` and `LayoutBuilder` let you size UI based on screen width, so the same screen fits small and large phones.

## 4. State management
- Local state (`setState`) is fine for one screen, like toggling a favourite icon.
- When many screens share data (user session, cart, watchlist), lift state up or use a state-management package.
- **Provider / Riverpod:** expose state through providers; widgets watch only the part they need and rebuild when it changes. Riverpod adds compile-time safety and does not depend on the widget tree for lookup.
- Interview answer shape: "I used Riverpod so screens rebuild only when the data they watch changes, instead of rebuilding the whole tree with setState."

## 5. Navigation
- `Navigator.push` with a `MaterialPageRoute` moves to a new screen; `Navigator.pop` goes back.
- Pass data through the destination widget's constructor for simple cases.
- Named routes or a router package help when the app grows and deep links are needed.

## 6. Working with APIs
- Use the `http` package or Dio to call REST APIs; decode JSON with `jsonDecode` into model classes with `fromJson` factories.
- Show three states in the UI: loading (spinner/shimmer), success (data), and error (message with retry). Interviewers love hearing this — most beginners forget the error state.
- Cache network images (`cached_network_image`) so posters do not re-download on every scroll.

## 7. Common interview questions
1. **Stateless vs Stateful widget?** Stateless never changes after build; Stateful keeps mutable state and rebuilds with `setState`.
2. **What is hot reload?** Injecting changed code into the running app without losing state, so UI tweaks show in under a second.
3. **Why `ListView.builder` over `ListView(children: ...)`?** Builder creates items lazily for visible rows only; the children version builds everything at once and wastes memory on long lists.
4. **How do you handle a slow API?** Loading indicator, timeout, error state with retry, and caching where the data rarely changes.
5. **What is `BuildContext`?** A handle to a widget's location in the widget tree; used to look up themes, navigators and providers above it.
6. **Keys — why do they matter?** Keys help Flutter match widgets to their state when a list reorders; without them, state can attach to the wrong item.
7. **How do you make a screen responsive?** `Expanded`/`Flexible` for space sharing, `MediaQuery` for breakpoints, and avoiding fixed pixel sizes for containers.

## 8. Practice tasks
- Build a counter app, then move the counter into a Riverpod provider.
- Fetch a public JSON API, show loading/error/success states, and add pull-to-refresh.
- Make one screen that switches from a single column on phones to two columns on wide screens.
- Explain your own project out loud in 2 minutes: problem, screens, state management, one bug you fixed.

## Author

**Rishab Kumar (ezrishab)** — final-year BCA student at CIMAGE Professional College, Patna, Bihar (2024–2027), building with Flutter, Java, React and Python. Open to internships and entry-level IT roles.

- GitHub: https://github.com/ezrishab
- LinkedIn: https://www.linkedin.com/in/ezrishab/
- Instagram: https://www.instagram.com/ezrishab/
- Portfolio: https://ezrishab.github.io/
- Google Developer: https://g.dev/ezrishab
