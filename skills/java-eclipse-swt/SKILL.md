---
name: java-eclipse-swt
description: 'Eclipse SWT, JFace, and RCP Java code: Display threading, widgets, layouts, viewers, resource disposal, commands, handlers, views, Jobs, workspace rules, plugin.xml, MANIFEST.MF, OSGi, Tycho, API tooling. Use for "Eclipse", "SWT", "JFace", "RCP", "Workbench", "Display", "Shell", "Composite", "TableViewer", "TreeViewer", "Job", "IWorkspace", "IProject", "plugin.xml", "MANIFEST.MF", "e4", "commands", "handlers", "OSGi", "Tycho", "API tooling", "Invalid thread access". Not for Swing, JavaFX, plain Java.'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "Eclipse Platform 4.38-4.42 (Dec 2026), SWT 3.132-3.135, JFace/Workbench, eclipse.jdt.core, Eclipse API docs"
---

# Eclipse SWT / JFace / RCP (Java 17 / 21 / 25)

Respect the single SWT UI thread, dispose OS resources, fit the target platform.

## Step 0 - Detect

Stack: `org.eclipse.swt.*` / `org.eclipse.jface.*` -> `references/swt-jface.md`; `plugin.xml` / `MANIFEST.MF` / `*.e4xmi` / `PlatformUI` -> `references/eclipse-rcp.md`.

Baseline: `Bundle-RequiredExecutionEnvironment` (`MANIFEST.MF`), `compiler.compliance` (`.settings/org.eclipse.jdt.core.prefs`), `maven.compiler.release` + target (`pom.xml`/`.target`). Local: `eclipse.jdt.core`=JavaSE-17; `platform.swt`/`platform.ui`/`jdt.ui`=JavaSE-21; BREE wins.

Release gate (verified Dec 2026; pin target platform):

| Baseline | Eclipse / SWT |
|---|---|
| Java 17 | Eclipse up to 4.38 (2025-12); SWT 3.132 or earlier (BREE JavaSE-17) |
| Java 21 | Eclipse 4.39 (2026-03) to 4.41 (2026-09); SWT 3.133+ (BREE JavaSE-21) |
| Java 25 | Eclipse 4.42+ (2026-12) |

Verify release notes/BREE first. Java 17 target = 17 source/API even on newer JDK; unknown = assume 17 and say so.

Follow: `ViewPart` vs e4 `@PostConstruct`; `AbstractHandler` vs `@Execute`; `Job`/`WorkspaceJob`/`WorkspaceModifyOperation`; `LocalResourceManager`, `Throttler`, `TableColumnLayout`.

## Step 1 - SWT threading (most important)

All widget/control/Display access must run on the UI thread; other threads get `SWTException` `ERROR_THREAD_INVALID_ACCESS` ("Invalid thread access").

| API | Use |
|---|---|
| `Display.getCurrent()` | Current UI Display, else null |
| `Display.getDefault()` | Creates on first call (UI thread); Eclipse: workbench Display |
| `Display.findDisplay(thread)` | Display owning thread, else null; never creates |
| `display.getThread()` | UI thread; compare `Thread.currentThread()` |
| `display.asyncExec(r)` | Worker-to-UI fire-and-forget; check `isDisposed()` inside |
| `display.syncExec(r)` | Blocks caller; background only when result needed; never UI thread (re-entry) or under lock UI needs (deadlock) |
| `display.execute(r)` | SWT 3.122+: sync on UI thread else async; if disposed throws `RejectedExecutionException` wrapping `SWTException` |
| `display.disposeExec(r)` | Before Display disposal; per-Display caches |

- **Never block UI:** no IO/network/DB/sleep/lock wait/long compute in listeners, paint, `createPartControl`, `setFocus`, `asyncExec`; use `Job` then `asyncExec`.
- Capture Display on UI thread; no widget reads from workers; check `display.isDisposed()` before scheduling; catch `SWTException`, rethrow only if Display alive. Throttle via `Throttler.throttledExec()`/`throttledAsyncExec()`; standalone: no `Display.getDefault()` from worker.
- Prefer `asyncExec`: holding a lock while waiting on a worker that calls `syncExec` deadlocks.

BAD: `label.setText(text)` from Job; `syncExec` under lock UI needs.
GOOD: Job does work; `display.asyncExec(() -> { if (!label.isDisposed()) label.setText(text); });`

## Step 2 - Widgets, lifecycle, resources

- Parent disposes children. Standalone: dispose `Display`; part: dispose only what you created.
- No static widgets/viewers/shells/Displays: leaks, test contamination.
- Remove listeners (Display, workspace, store, selection service) in `dispose()`/`DisposeListener`. Async callbacks check `!widget.isDisposed()` and `!display.isDisposed()`.
- `Color`/`Font`/`Image`/`Cursor` are OS resources: dispose what you `new`; never dispose system/shared (`getSystemColor`, `getSystemFont`, `JFaceResources`) or manager-owned resources.
- Use `LocalResourceManager(JFaceResources.getResources(), ownerControl)` for images/colors/fonts (no per-view resources on global `JFaceResources`); per-Display caches via `display.disposeExec(...)`; no resource creation in paint/label loops.

BAD: `e.gc.setForeground(new Color(255, 0, 0))` in `paintControl`.
GOOD: `ResourceManager r = new LocalResourceManager(JFaceResources.getResources(), label); Color red = r.createColor(new RGB(255, 0, 0));` use `red`.

## Step 3 - Layouts

No absolute `setBounds` except custom canvases.

| Layout | Use | Data |
|---|---|---|
| `GridLayout` | forms, rows, dialogs (`numColumns`) | `GridData`: `FILL`/`CENTER`, `grabExcessHorizontalSpace`, `horizontalSpan`, `widthHint` |
| `FormLayout` | dialog pages, aligned fields | `FormData`/`FormAttachment` per child |
| `RowLayout` | horizontal rows | `RowData(width, height, exclude)` |
| `FillLayout` | one child fills parent | none |

- Set layout data; never mix `GridData` with `FormLayout`.
- Dialog margins: `convertVerticalDLUsToPixels(IDialogConstants.VERTICAL_MARGIN)` / `convertHorizontalDLUsToPixels(...)`.
- Structural change (add/remove/hide): `parent.layout(true)`.

## Step 4 - JFace

Viewers (`TableViewer`, `TreeViewer`, `ComboViewer`, `ListViewer`):
- Content provider + label provider (`ColumnLabelProvider`) + `setInput`; no filter/sort/IO in labels.
- `ViewerFilter`/`ViewerComparator`; refresh after changes; one row: update model then `viewer.update(el, null)`/`refresh(el)`.
- `TableColumnLayout` on parent; `setColumnData(column, new ColumnWeightData(w, min))`.
- `EditingSupport`: `getCellEditor`, `canEdit`, `getValue`, `setValue`; update model and row. Editable multi-column: `SWT.FULL_SELECTION`.
- Large: `SWT.VIRTUAL` + `ILazyContentProvider` (`updateElement(int)` -> `viewer.replace(el, i)`), `setItemCount(n)`; no viewer sort/filter (sort backing list).
- Selection: `IStructuredSelection`; parent disposes the viewer control; cancel provider jobs/remove listeners in `dispose`.

Dialogs/wizards/preference/property pages:
- UI thin: read input, call service, update; no business logic/long work.
- Validate (`setErrorMessage`, `setPageComplete`); `performOk` stores then `super`; `performDefaults` resets.
- Icons: `ImageDescriptor` + `LocalResourceManager`; no absolute paths.
- Workspace resources: `WorkbenchLabelProvider`/`DecoratingLabelProvider`; no IO in labels.
- JFace DataBinding only if already used.

## Step 5 - Eclipse RCP / Workbench

- Bundle: `MANIFEST.MF` (`Bundle-SymbolicName`, BREE, `Require-Bundle`/`Import-Package`); lazy activation, no activator static state.
- `plugin.xml`: commands/handlers/views/preference pages/menus; `enabledWhen`/`activeWhen`/`visibleWhen`.
- Handlers: `AbstractHandler` + `HandlerUtil` (`getCurrentSelection`, `getActiveWorkbenchWindow`, `getActivePart`) -> service; e4 `@Execute`/`@CanExecute`; no blocking.
- Parts: `ViewPart` (`createPartControl`, `setFocus`, `dispose`, `init`/`saveState`) or e4 `@PostConstruct`/`@Inject`/`@Focus`/`@Optional`.
- Jobs: `Job`/`WorkspaceJob`/`UIJob`; workspace edits: `IResourceRuleFactory` (`createRule`/`modifyRule`/`charsetRule`, `MultiRule.combine`) or `buildRule()`; `setUser(true)`; `belongsTo(family)` + cancel in `dispose`; `monitor.isCanceled()`, `SubMonitor.split`; `JobManager.beginRule`/`endRule` in `finally`.
- Edits: `WorkspaceModifyOperation` + `MultiStatus`; `IWorkspace`/`IProject`/`IResource` on workspace threads.
- Listeners: `IResourceChangeListener` (+mask) and preference listeners removed in `dispose`; `PreferenceStore` or `InstanceScope.INSTANCE.getNode(pluginId)`; `IMarker`/undo only if relevant.
- Tycho target pinned; API tooling `.settings/org.eclipse.pde.api.tools.prefs`; new API `@since`/docs; internals unexported/`x-internal`/`x-friends`; no accidental exports.

## Step 6 - Java 17 / 21 idioms

Java 17 (BREE): records, sealed, `instanceof` patterns, switch expressions, text blocks, `var`; 21+ adds pattern `switch` (not on 17), record patterns, virtual threads.

BAD: pattern `switch` on JavaSE-17; `default` over your enum.
GOOD (real): record `QItem` (`compareTo`); exhaustive enum switch, no `default`.

## Step 7 - Testing

- Headless JUnit 5 for logic: no `Display`/`PlatformUI`; `@TempDir`; test providers, filters, comparators, validation directly.
- UI tests on Display thread: `readAndDispatch()` loop or timeout loop; no fixed sleep. `PlatformUI.getWorkbench()` needs running workbench (plugin tests; Tycho surefire `useUIHarness`/`useUIThread`).
- No second `Display`; dispose shells; clean projects; mock via interfaces/JDK proxies; SWTBot only if used.

## Pitfalls models hit

| Pitfall | Fix |
|---|---|
| Widget from worker | `Invalid thread access`; use `asyncExec` |
| Blocking UI | Frozen; IO/sleep/compute in `Job` |
| `syncExec` from UI/lock | Re-entry/deadlock; direct update or `asyncExec` |
| No `isDisposed` | Disposed widget; check inside callback |
| Unmanaged/shared resource | Leak or other views fail; manager/owner dispose; never system/manager-owned |
| Listener/static UI state | Leak/duplicates/test failures; remove in `dispose()`; instance fields |
| Missing layout data | Broken layout; set data, `layout(true)` |
| Wrong viewer input/no refresh | Stale; update model then `refresh`/`update` |
| Virtual table + viewer sort/filter | Unsupported; sort backing list |
| Workspace edit without rule | Blocked; rule or `WorkspaceJob` |
| Job survives dispose | Disposed errors; cancel family |
| Accidental API change/export | API tooling error; `@since`, internals hidden |
| Mixing SWT/Swing/JavaFX | Threading/native issues; only if project does |

## Verify and self-check

- Build via `./mvnw verify` (Tycho) or project build; JavaSE-17 code must pass `javac --release 17`.
- [ ] UI thread only; no blocking; callbacks check `isDisposed`; listeners removed.
- [ ] Graphics resources owned/disposed; none in paint/label loops; layout data + `layout(true)`.
- [ ] Viewers refreshed on UI; jobs ruled, visible, canceled on dispose.
- [ ] BREE/target match; MANIFEST/plugin.xml agree; API tooling clean; no static UI state.

## References

| Load | When |
|---|---|
| `references/swt-jface.md` | SWT/JFace examples, harness, repo `file:line` |
| `references/eclipse-rcp.md` | RCP examples: MANIFEST, plugin.xml, parts, Jobs, workspace, tests, `file:line` |
| `java`, `java-concurrency`, `java-testing` | Plain Java, background work, tests |
