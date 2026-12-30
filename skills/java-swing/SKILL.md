---
name: java-swing
description: 'Build, review, and fix Java Swing/AWT desktop UIs (17/21/25 LTS): EDT threading, SwingWorker, layout managers, JTable/TableModel, dialogs, actions, painting, leaks, headless tests. Use for "Swing", "AWT", "JFrame", "JDialog", "JPanel", "JTable", "TableModel", "SwingWorker", "SwingUtilities", "invokeLater", "EDT", "Event Dispatch Thread", "desktop UI", "layout manager", "look and feel". Not for JavaFX, SWT, executors (java-concurrency), or tests (java-testing).'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "Java SE 17/21/25 Swing/AWT API docs, Java SE Swing tutorial, local java skill"
---

# Java Swing / AWT (17 / 21 / 25 LTS)

Swing/AWT ship in the JDK (`java.desktop`), are maintained, and are not deprecated. No
dependencies; use FlatLaf/AssertJ Swing only if already present. Examples:
`references/patterns.md`.

## Step 0 - Baseline and toolkit

Release from build (`java`); unknown: assume 17. Swing APIs are unchanged across 17/21/25;
use final Java 17+ features, never preview. Check the toolkit and style first:
`javax.swing`/`java.awt` = Swing, `javafx` = JavaFX, `org.eclipse.swt` = SWT; keep existing
LAF (`UIManager.getLookAndFeel()`, FlatLaf), layouts, factories, tests. Never mix toolkits;
`JFXPanel` only for required JavaFX embedding.

- **LAF.** Set once on EDT before components: project FlatLaf setup (`FlatLightLaf.setup()`)
  or `UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName())` in try/catch
  (pattern 1). Use `UIManager` defaults; never switch LAF per window or restyle unasked.
- **HiDPI.** JDK scaling is automatic; let layouts and `pack()` adapt. No absolute pixels or
  `-Dsun.java2d.uiScale`.

## Threading - EDT rules

Create and mutate components only on the Event Dispatch Thread (EDT); `main` only calls
`SwingUtilities.invokeLater(...)`.

| Task | Do | Never |
|---|---|---|
| UI changes | Create, show, mutate on EDT | `setVisible`, `setText`, `add`, model setters off EDT |
| Background | `SwingWorker`/`ExecutorService` (patterns 2, 3); apply via `process`/`done`/`invokeLater` | Sleep, I/O, DB, HTTP, compute, `Future.get` on EDT; UI calls from worker |
| Wait for EDT | `invokeAndWait` from non-EDT only | On EDT: `Error: Cannot call invokeAndWait from the event dispatcher thread` |
| Delay/repeat | `javax.swing.Timer` (EDT callback) | `java.util.Timer` touching Swing |
| Model rows | Mutate + `fire*` on EDT | Row changes off EDT or without `fire*` |

- **SwingWorker.** `doInBackground` off EDT; `publish` -> `process` on EDT; `setProgress`
  0..100 (listener on EDT); `done` on EDT. Cancel with `cancel(true)` and `isCancelled()`;
  `get()` in `done` throws `ExecutionException` (unwrap `getCause()`). New worker per run.
- **Never block EDT.** No `Future.get`, `join`, latch, sleep, or waiting on background. A
  modal dialog from an EDT handler is fine (nested event loop); open it from
  `done()`/`invokeLater` after background work. Waiting on EDT while a worker needs EDT
  deadlocks.
- **invokeLater** is fire-and-forget; **invokeAndWait** only for non-EDT callers needing a
  result. Copy inputs, return immutable snapshots; only EDT mutates models/components;
  never share mutable lists/models/DTOs across threads.
- **Guards.** `assert SwingUtilities.isEventDispatchThread();` in callbacks plus real checks
  at boundaries. No `Thread.sleep` on EDT.

## Components and layout

- **Window/dialogs.** One main `JFrame` with `EXIT_ON_CLOSE`; dialogs and secondary
  windows use `DISPOSE_ON_CLOSE` + `dispose()` (never `System.exit` there). Set close
  operation explicitly; `pack()`, then `setLocationRelativeTo(owner/null)`; never `setSize`
  after `pack()`; minimum after `pack()` if needed. Dialog: parented, modal when
  caller waits, validate before `dispose()`, `getRootPane().setDefaultButton(ok)`, ESC ->
  dispose via root InputMap/ActionMap, return result or `null`; `JOptionPane` for simple
  alerts. After add/remove on a visible container: `revalidate(); repaint();`.
- **Layout.** `BorderLayout` regions, `GridBagLayout` forms via `GridBagConstraints` helper
  (pattern 6), `BoxLayout` stacks, `GridLayout` cells, `FlowLayout` button rows. No
  `setLayout(null)`/`setBounds`; preferred size only for custom canvases; text sizes from
  columns/rows.
- **JTable.** `AbstractTableModel` over `List<Record>`; immutable snapshots, not the live
  list. `getColumnClass` (`Integer.class`, `Boolean.class`) gives numeric sort and matching
  renderer/editor. Fire on EDT: insert `fireTableRowsInserted`, update
  `fireTableRowsUpdated`/`fireTableCellUpdated`, batch `fireTableDataChanged`; never change
  rows without firing. Sorter: `new TableRowSorter<>(model)` + `setRowSorter` (or
  `setAutoCreateRowSorter(true)`); convert view indices via
  `convertRowIndexToModel`/`convertColumnIndexToModel`. `JList`/`JComboBox`: update
  `ListModel`/`ComboBoxModel` on EDT; keep the component.
- **Renderers/editors.** Custom renderer extends `DefaultTableCellRenderer` (one reusable
  instance); editor: `DefaultCellEditor` or `AbstractCellEditor`. Editable column: override
  `isCellEditable` + `setValueAt` (replace record, fire on EDT).
- **Actions.** One `Action` (`AbstractAction`, NAME/SHORT_DESCRIPTION) shared by
  `JMenuItem`, toolbar (`JToolBar.add(action)`/`JButton`), key binding;
  `setEnabled`/`isEnabled` state drives all linked widgets. Shortcut: root pane
  `getInputMap(WHEN_IN_FOCUSED_WINDOW)` + `getActionMap()` (pattern 8). `ACCELERATOR_KEY`
  on a menu item installs its own shortcut; do not bind it twice.

## Resources, painting, leaks

- **Resources.** Prefer `UIManager` fonts/colors/icons over hardcoded pixels/fonts/colors.
  Load large/remote images off EDT (`ImageIO.read` in worker/executor) or use small bundled
  icons; apply on EDT; flush discarded images (`imageIcon.getImage().flush()`). No
  `Font`/`Color`/`RenderingHints` per paint or cell; cache them.
- **Painting.** Override `paintComponent`, call `super.paintComponent(g)`, use a copy:
  `Graphics2D g2 = (Graphics2D) g.create(); try { ... } finally { g2.dispose(); }`. No
  I/O/sleep/heavy work/component mutation in paint; state changes call `repaint()`. Painting
  is on EDT.
- **Leaks.** Long-lived subjects (model, timer, executor, static registry) remove listeners
  on window close: in `windowClosed`/dispose stop `javax.swing.Timer`, `cancel(true)`
  workers, remove `PropertyChangeListener`/model listeners. No static window caches; avoid
  lambdas capturing windows or large graphs. Pattern 9.

## Testing

- Run logic headless: `-Djava.awt.headless=true`. `AbstractTableModel`, `JTable`, and
  `invokeAndWait` work; `JFrame`/`JDialog` throw `HeadlessException`.
- Wrap model access and EDT asserts in `invokeAndWait` from the test thread (never EDT).
  Async: count down a latch in `done()`/`invokeLater`, `await(timeout, unit)`, then assert
  on EDT. No `Thread.sleep` polling.
- UI tests only if the project already uses AssertJ Swing, FEST-Swing, or
  `java.awt.Robot` (never add one). They need a display (xvfb/CI), not headless mode.
- Assert EDT explicitly (`if (!SwingUtilities.isEventDispatchThread()) throw new AssertionError(...)`),
  not only `assert`. Pattern 10. JUnit/mocking: `java-testing`; executors: `java-concurrency`.

## Java 17+ idioms

- Records for rows, worker results/events, and sealed action types; exhaustive pattern
  `switch` on 21+, `instanceof` patterns or enum switch on 17.
- Switch expressions for column/status mapping; `var` for obvious locals; text blocks for
  HTML/messages; keep Swing APIs conventional.
- EDT stays platform-backed; executors/virtual threads are for background work only
  (`java-concurrency`).

## Pitfalls models hit

| BAD | GOOD |
|---|---|
| UI touched off EDT (`main`, worker, `JOptionPane`) | All UI via `invokeLater`/EDT |
| Sleep, HTTP, JDBC, long compute in listener/EDT | `SwingWorker`/executor; apply result on EDT |
| `invokeAndWait` on EDT | `invokeLater` or direct call; wait only off EDT |
| EDT waits on `Future.get`/latch while worker needs EDT/dialog | Never block EDT; open dialog from `done()`/`invokeLater` |
| `TableModel` rows changed off EDT or without `fire*` | Mutate + `fire*` on EDT; immutable snapshots |
| `setSize` after `pack()` | `pack()`, minimum size, `setLocationRelativeTo(null)` |
| `setLayout(null)` + `setBounds` | Layout managers, GridBag helper, `revalidate/repaint` |
| Swing mixed with JavaFX/SWT without need | One toolkit; `JFXPanel` only for explicit interop |
| `java.util.Timer` callback touches Swing | `javax.swing.Timer` or `invokeLater`; stop on dispose |
| Long-lived model/list holds window listener | Remove on `windowClosed`; stop timers/workers; no static caches |
| Empty catch in EDT listener/`done()` | Log with context; error on EDT; restore interrupt |
| `EXIT_ON_CLOSE` on dialog/secondary window | `EXIT_ON_CLOSE` main frame only; `DISPOSE_ON_CLOSE` + `dispose()` |
| Worker and EDT share mutable rows | Worker returns immutable result; EDT owns model |
| `getColumnClass` `Object`; view row as model row | Typed classes; `convertRowIndexToModel` |

## Self-check

- [ ] Release known; Swing only; existing LAF/layout/tests kept; LAF set before components.
- [ ] UI creation/mutation on EDT; guards in callbacks; no sleep/I/O/DB/HTTP/compute/blocking wait on EDT.
- [ ] Background via `SwingWorker`/executor; result via `process`/`done`/`invokeLater`; immutable handoff; cancel/exceptions handled.
- [ ] `javax.swing.Timer` for UI delays, stopped on dispose; no `java.util.Timer` touching UI.
- [ ] Rows + `fire*` on EDT; typed `getColumnClass`; sorter view/model conversion; immutable snapshots.
- [ ] `pack()` then `setLocationRelativeTo`; no `setSize`/null layout; minimum after pack; `revalidate/repaint` on change.
- [ ] Dialogs parented/modal, validate, default button, ESC cancel, `dispose()`; one `Action` shared by menu/toolbar/key binding via InputMap/ActionMap; `setEnabled`.
- [ ] Images off EDT; no `Font`/`Color` per paint/cell; `paintComponent` calls super, disposes copy; `Image.flush()`.
- [ ] Listeners removed, timers stopped, workers cancelled, no static window caches; headless tests with latches/`invokeAndWait` timeouts, no sleeps; UI tests only with existing display framework.

## References and related skills

| Load | When |
|---|---|
| `references/patterns.md` | 10 compile-checked examples: startup, worker, executor, table, dialog, GridBag, Timer, Action, dispose, headless |
| `java`, `java-concurrency`, `java-testing` | Language baseline, threads, JUnit |
| `java-javafx`, `java-eclipse-swt` | Other desktop toolkits; never mix |
