# SWT and JFace - worked examples

Checked against Eclipse sources and SWT 3.135 (Dec 2026). Paths are relative to `/Users/haiodo/Develop/repos`. Code is illustrative; compile against your target SWT/JFace jars. Imports omitted: SWT in `org.eclipse.swt.*`, viewers in `org.eclipse.jface.viewers`, jobs in `org.eclipse.core.runtime.jobs`. See `SKILL.md`.

## 1. Standalone SWT shell with GridLayout

```java
public final class HelloSwt {
    public static void main(String[] args) {
        Display display = new Display();
        Shell shell = new Shell(display);
        shell.setText("Hello");

        GridLayout layout = new GridLayout(2, false);
        layout.marginWidth = 10;
        layout.marginHeight = 10;
        layout.horizontalSpacing = 8;
        shell.setLayout(layout);

        Label label = new Label(shell, SWT.NONE);
        label.setText("Name:");

        Text text = new Text(shell, SWT.BORDER);
        GridData textData = new GridData(SWT.FILL, SWT.CENTER, true, false);
        textData.widthHint = 200;
        text.setLayoutData(textData);

        Button button = new Button(shell, SWT.PUSH);
        button.setText("OK");
        GridData buttonData = new GridData(SWT.END, SWT.CENTER, false, false);
        buttonData.horizontalSpan = 2;
        button.setLayoutData(buttonData);
        button.addSelectionListener(new SelectionAdapter() {
            @Override
            public void widgetSelected(SelectionEvent event) {
                button.setText("Hello, " + text.getText());
            }
        });

        shell.pack();
        shell.open();
        while (!shell.isDisposed()) {
            if (!display.readAndDispatch()) {
                display.sleep();
            }
        }
        display.dispose();
    }
}
```

- Create widgets and the `Display` on the UI thread; `Display.getDefault()` creates one if absent.
- Set a layout on every `Composite` and `GridData` on children that fill, span, or need a hint.
- Dispose the `Display` after the event loop; never call `text.getText()` from a worker.

## 2. Threading and background work

| Situation | Call |
|---|---|
| Already on the UI thread (`display.getThread() == Thread.currentThread()`) | Update widgets directly |
| On a worker, result not needed | `display.asyncExec(update)` |
| On a worker, must wait for the result | `display.syncExec(update)` (rare; never while holding a lock the UI thread needs) |
| Either thread, no blocking required | `display.execute(update)` on SWT 3.122+ |
| Per-Display cleanup | `display.disposeExec(cleanup)` |

`Display.getCurrent()` returns the current UI thread's Display, else `null`; `Display.findDisplay(thread)` returns the owning Display, else `null`, and never creates one.

### Disposal-safe UI update

```java
static void updateLabel(Display display, Label label, String message) {
    if (display.isDisposed()) {
        return;
    }
    try {
        display.asyncExec(() -> {
            if (!label.isDisposed()) {
                label.setText(message);
            }
        });
    } catch (SWTException e) {
        // Scheduling can race with Display disposal; ignore only that case.
        if (!display.isDisposed()) {
            throw e;
        }
    }
}
```

`Display.execute(Runnable)` (real: `eclipse.platform.swt/bundles/org.eclipse.swt/Eclipse SWT/cocoa/org/eclipse/swt/widgets/Display.java:650-660`, SWT 3.122+) is the built-in check: `syncExec` on the UI thread, `asyncExec` otherwise; if disposed it throws `RejectedExecutionException` wrapping `SWTException`. Still check widget disposal.

### Worker and Job example

Capture the Display on the UI thread; do not call `label.getDisplay()` or any widget method from the worker.

```java
Job loadJob = new Job("Load people") {
    @Override
    protected IStatus run(IProgressMonitor monitor) {
        List<Person> people = loadPeople(monitor); // no UI access here
        if (monitor.isCanceled()) {
            return Status.CANCEL_STATUS;
        }
        if (display.isDisposed()) {
            return Status.OK_STATUS;
        }
        display.asyncExec(() -> {
            if (!viewer.getControl().isDisposed()) {
                viewer.setInput(people);
            }
        });
        return Status.OK_STATUS;
    }
};
loadJob.setUser(true);
loadJob.schedule();
```

`display` and `viewer` were captured on the UI thread when the view was created. In an Eclipse view, override `belongsTo` and cancel the job in `dispose` (see `eclipse-rcp.md`).

### Deadlock shape

BAD:

```java
synchronized (lock) {
    display.syncExec(() -> updateUi()); // UI thread may be waiting for lock
}
```

If the UI thread waits on a worker while holding `lock` and that worker calls `syncExec`, neither proceeds. Prefer `asyncExec`; never wait on the UI thread while holding a lock a worker needs. Real: `eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/AbstractWorkingSetManager.java:389-395` uses `asyncExec` on a background thread to avoid deadlock.

### Throttling rapid updates

`org.eclipse.jface.util.Throttler` coalesces bursts with an `AtomicBoolean` and schedules through `asyncExec` / `timerExec`:

```java
Throttler refresh = new Throttler(display, Duration.ofMillis(50), this::refreshViewer);
refresh.throttledExec();      // may run synchronously on the UI thread
refresh.throttledAsyncExec(); // returns before the runnable runs
```

Call from any thread on model change. Source: `eclipse.platform.ui/bundles/org.eclipse.jface/src/org/eclipse/jface/util/Throttler.java:99-124`.

## 3. TableViewer with content, label, filter, sort, editing, layout

```java
static final class Person {
    private String name;
    Person(String name) { this.name = name; }
    String name() { return name; }
    void name(String name) { this.name = name; }
}

static TableViewer createViewer(Composite parent, List<Person> people, String filterPrefix) {
    // The parent composite must have the table as its only child for TableColumnLayout.
    TableViewer viewer = new TableViewer(parent, SWT.BORDER | SWT.FULL_SELECTION | SWT.MULTI);
    viewer.getTable().setHeaderVisible(true);
    viewer.getTable().setLinesVisible(true);
    viewer.setContentProvider(ArrayContentProvider.getInstance());

    TableColumnLayout columns = new TableColumnLayout(); // org.eclipse.jface.layout
    parent.setLayout(columns);

    TableViewerColumn nameColumn = new TableViewerColumn(viewer, SWT.NONE);
    nameColumn.getColumn().setText("Name");
    nameColumn.setLabelProvider(new ColumnLabelProvider() {
        @Override
        public String getText(Object element) {
            return element instanceof Person person ? person.name() : "";
        }
    });
    // ColumnWeightData is in org.eclipse.jface.viewers
    columns.setColumnData(nameColumn.getColumn(), new ColumnWeightData(1, 120, true));

    TextCellEditor editor = new TextCellEditor(viewer.getTable());
    nameColumn.setEditingSupport(new EditingSupport(viewer) {
        @Override protected CellEditor getCellEditor(Object element) { return editor; }
        @Override protected boolean canEdit(Object element) { return element instanceof Person; }
        @Override protected Object getValue(Object element) {
            return element instanceof Person person ? person.name() : "";
        }
        @Override protected void setValue(Object element, Object value) {
            if (element instanceof Person person) {
                person.name(String.valueOf(value));
                viewer.update(person, null);
            }
        }
    });

    viewer.addFilter(new ViewerFilter() {
        @Override
        public boolean select(Viewer v, Object parentElement, Object element) {
            return element instanceof Person person && person.name().startsWith(filterPrefix);
        }
    });
    viewer.setComparator(new ViewerComparator() {
        @Override
        public int compare(Viewer v, Object a, Object b) {
            String left = a instanceof Person p ? p.name() : "";
            String right = b instanceof Person q ? q.name() : "";
            return left.compareToIgnoreCase(right);
        }
    });
    viewer.setInput(people);
    return viewer;
}
```

- Real: `eclipse.jdt.ui/org.eclipse.jdt.ui/ui refactoring/org/eclipse/jdt/internal/ui/refactoring/IntroduceParameterObjectWizard.java:574-594` (per-column `EditingSupport` + `TableColumnLayout`).
- `TableColumnLayout` belongs on the composite whose only child is the table; `SWT.FULL_SELECTION` is required for editable multi-column tables (`TableViewer` Javadoc).
- Model change: update object then `viewer.update(element, null)`; filter/input change: `viewer.refresh()`.
- Selection: `viewer.getStructuredSelection()` returns `IStructuredSelection` (`getFirstElement()`, `toList()`); avoid row indices.
- `TreeViewer`: same pattern with `ITreeContentProvider`, `LabelProvider`/`TreeViewerColumn` (`ColumnLabelProvider`), and `TreeColumnLayout`; `ComboViewer`/`ListViewer` pair `ArrayContentProvider.getInstance()` with a `LabelProvider`.

## 4. Virtual TableViewer for large data

```java
static final class ResultsTable {
    private final TableViewer viewer;
    private final List<String> items = new ArrayList<>();

    ResultsTable(Composite parent) {
        viewer = new TableViewer(parent, SWT.VIRTUAL | SWT.FULL_SELECTION | SWT.BORDER);
        viewer.getTable().setHeaderVisible(true);
        viewer.setContentProvider(new ILazyContentProvider() {
            @Override
            public void updateElement(int index) {
                viewer.replace(index < items.size() ? items.get(index) : null, index);
            }
            @Override public void inputChanged(Viewer v, Object oldInput, Object newInput) { }
            @Override public void dispose() { }
        });
        viewer.setInput(new Object[0]); // installs the provider; rows come from updateElement
    }

    void setItems(List<String> newItems) {
        items.clear();
        items.addAll(newItems);
        viewer.setItemCount(items.size());
        viewer.refresh();
    }
}
```

- `updateElement(int index)` must call `viewer.replace(element, index)`; `setItemCount(n)` sets the row count.
- `TableViewer` Javadoc: `ILazyContentProvider` disables viewer sort/filter; sort the backing list, then `setItemCount` + `refresh`. Avoid `table.getItems()` on large tables.
- Real: `eclipse.platform.ui/bundles/org.eclipse.text.quicksearch/src/org/eclipse/text/quicksearch/internal/ui/QuickSearchDialog.java:812-813` (`SWT.VIRTUAL`), `:1616-1621` (`updateElement`), `:1286-1296` (refresh).

## 5. Resources, disposal, listeners

### LocalResourceManager owns images, colors, fonts

```java
ResourceManager resources = new LocalResourceManager(JFaceResources.getResources(), button);
Color background = resources.createColor(new RGB(240, 240, 240));
button.setBackground(background);
```

- The manager adds a `DisposeListener` to `button`; resources allocated through it are released when the button is disposed (`eclipse.platform.ui/bundles/org.eclipse.jface/src/org/eclipse/jface/resource/LocalResourceManager.java:58-61`).
- Do not call `dispose()` on `background` or anything returned by `ResourceManager`; never allocate per-view resources on global `JFaceResources`; use a `LocalResourceManager` child.
- Icons from a bundle (`ImageDescriptor` + manager, real: `ResourceInfoPage.java:339-344`):

```java
ResourceManager imageResources = new LocalResourceManager(JFaceResources.getResources(), toolBar);
Bundle bundle = FrameworkUtil.getBundle(getClass());
URL iconUrl = FileLocator.find(bundle, IPath.fromOSString("icons/sample.svg"), null);
Image icon = imageResources.create(ImageDescriptor.createFromURL(iconUrl));
toolItem.setImage(icon);
```

The owner argument must be a `Control` (`ToolBar`, `Composite`, `Button`); `ToolItem` is not a `Control`, so bind the manager to the toolbar that owns it. `IPath` is `org.eclipse.core.runtime.IPath`. Raw SWT resources from `new Color(display, rgb)`, `new Font(display, data)`, or `new Image(display, ...)` must be disposed in the owner's `dispose()`/`DisposeListener`. Never dispose `display.getSystemColor(...)`, `display.getSystemFont()`, or global `JFaceResources` resources.

### Display.disposeExec for per-Display caches

```java
private final Map<Display, Map<RGB, Color>> caches = new HashMap<>();

Color colorFor(RGB rgb) {
    Display display = Objects.requireNonNull(Display.getCurrent(), "UI thread required");
    Map<RGB, Color> cache = caches.computeIfAbsent(display, d -> {
        Map<RGB, Color> created = new HashMap<>();
        d.disposeExec(() -> disposeColors(created));
        return created;
    });
    return cache.computeIfAbsent(rgb, key -> new Color(display, key));
}

private static void disposeColors(Map<RGB, Color> cache) {
    for (Color color : cache.values()) {
        if (!color.isDisposed()) {
            color.dispose();
        }
    }
    cache.clear();
}
```

Real: `eclipse.platform.ui/bundles/org.eclipse.ui.editors/src/org/eclipse/ui/internal/editors/text/SharedTextColors.java:53-56` uses `display.disposeExec(() -> dispose(display))`.

### Symmetric listener removal and image disposal

```java
final class ResizeImage implements Listener, DisposeListener {
    private final Control control;
    private Image image;

    ResizeImage(Control control) {
        this.control = control;
        control.addListener(SWT.Resize, this);
        control.addDisposeListener(this);
    }
    @Override public void handleEvent(Event event) {
        // redraw or recreate the cached image for the new size
    }
    @Override public void widgetDisposed(DisposeEvent event) {
        control.removeListener(SWT.Resize, this);
        control.removeDisposeListener(this);
        if (image != null && !image.isDisposed()) {
            image.dispose();
        }
    }
}
```

Real: `eclipse.platform.ui/bundles/org.eclipse.e4.ui.css.swt/src/org/eclipse/e4/ui/css/swt/properties/GradientBackgroundListener.java:73-77` removes both listeners and disposes its image only if owned.

## 6. Preference page and FormLayout dialog

### PreferencePage: performOk / performDefaults

```java
public final class AutoSavePreferencePage extends PreferencePage {
    private static final String PREF_AUTOSAVE = "autosave.enabled";
    private final IPreferenceStore store;
    private Button autoSaveButton;

    public AutoSavePreferencePage(IPreferenceStore store) {
        this.store = store;
        setPreferenceStore(store);
    }

    @Override
    protected Control createContents(Composite parent) {
        Composite body = new Composite(parent, SWT.NONE);
        body.setLayout(new GridLayout(1, false));
        autoSaveButton = new Button(body, SWT.CHECK);
        autoSaveButton.setText("Save automatically");
        autoSaveButton.setSelection(store.getBoolean(PREF_AUTOSAVE));
        return body;
    }

    @Override
    public boolean performOk() {
        store.setValue(PREF_AUTOSAVE, autoSaveButton.getSelection());
        return super.performOk();
    }

    @Override
    protected void performDefaults() {
        autoSaveButton.setSelection(store.getDefaultBoolean(PREF_AUTOSAVE));
        super.performDefaults();
    }
}
```

Rules: `performOk` persists edited values and returns `super.performOk()`; `performDefaults` resets widgets from `getDefault...` and calls `super.performDefaults()`. Validate before accepting and keep IO out of `createContents`. Real: `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/dialogs/AutoSavePreferencePage.java:107-130`.

### FormLayout with DLU margins

Inside a `Dialog`, `DialogPage`, or `WizardPage`:

```java
Composite body = new Composite(parent, SWT.NONE);
FormLayout layout = new FormLayout();
layout.marginHeight = convertVerticalDLUsToPixels(IDialogConstants.VERTICAL_MARGIN);
layout.marginWidth = convertHorizontalDLUsToPixels(IDialogConstants.HORIZONTAL_MARGIN);
layout.spacing = convertHorizontalDLUsToPixels(IDialogConstants.HORIZONTAL_SPACING);
body.setLayout(layout);

Label nameLabel = new Label(body, SWT.NONE);
nameLabel.setText("Name:");
FormData labelData = new FormData();
labelData.left = new FormAttachment(0, 0);
nameLabel.setLayoutData(labelData);

Text nameText = new Text(body, SWT.BORDER);
FormData textData = new FormData();
textData.left = new FormAttachment(nameLabel, 8);
textData.right = new FormAttachment(100, 0);
nameText.setLayoutData(textData);
```

Real: `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/views/markers/QuickFixPage.java:113-117` builds this `FormLayout` in a `WizardPage`. Outside a dialog page, use `Dialog.convertVerticalDLUsToPixels(fontMetrics, id)` / `convertHorizontalDLUsToPixels(fontMetrics, id)`.

## 7. Test harness

### Event pumping with timeout

`UITestUtil.processEvents()` drains the queue with `while (display.readAndDispatch())` (`eclipse.platform.ui/tests/org.eclipse.ui.tests.harness/src/org/eclipse/ui/tests/harness/util/UITestUtil.java:154-158`). For asynchronous work, wait on a condition with a deadline instead of a fixed sleep:

```java
static boolean processEventsUntil(Display display, BooleanSupplier condition, long timeoutMillis) {
    long deadline = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(timeoutMillis);
    while (!condition.getAsBoolean()) {
        if (display.isDisposed() || System.nanoTime() >= deadline) {
            return false;
        }
        if (!display.readAndDispatch()) {
            display.timerExec(10, () -> { }); // wake briefly so the deadline is checked again
            display.sleep();
        }
    }
    return true;
}
```

Usage in a UI test:

```java
Shell shell = new Shell(display);
TableViewer viewer = new TableViewer(shell, SWT.NONE);
// configure providers, schedule a Job ...
boolean done = processEventsUntil(display,
        () -> viewer.getTable().getItemCount() == 3, 5_000);
assertTrue("rows did not arrive", done);
shell.dispose();
```

- Run UI tests on the Display thread of the harness. In Eclipse plugin tests use `PlatformUI.getWorkbench().getDisplay()`; do not create a second Display under a running workbench.
- `PlatformUI.getWorkbench()` throws if the workbench is not running. Test model, content providers, filters, comparators, and validation headless with JUnit 5 instead; use `@TempDir` for files and temporary project locations, clean projects created in the real workspace, and avoid SWTBot unless the project already depends on it.

## 8. Real repo examples (file:line)

| Pattern | Location |
|---|---|
| `Display.execute`: sync on UI thread, async otherwise; disposed check | `eclipse.platform.swt/bundles/org.eclipse.swt/Eclipse SWT/cocoa/org/eclipse/swt/widgets/Display.java:650-660` |
| `Throttler`: CAS guard + `isDisposed` + `asyncExec`/`timerExec` | `eclipse.platform.ui/bundles/org.eclipse.jface/src/org/eclipse/jface/util/Throttler.java:99-124` |
| Update immediately on UI thread, else `asyncExec` with disposed check | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/extensions/org/eclipse/ui/model/WorkbenchContentProvider.java:127-139` |
| `asyncExec` on background thread to avoid deadlock | `eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/AbstractWorkingSetManager.java:389-395` |
| `LocalResourceManager` disposes with owner control | `eclipse.platform.ui/bundles/org.eclipse.jface/src/org/eclipse/jface/resource/LocalResourceManager.java:58-61` |
| `LocalResourceManager` + `ImageDescriptor` for a button icon | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/dialogs/ResourceInfoPage.java:339-344` |
| Symmetric listener removal + image disposal | `eclipse.platform.ui/bundles/org.eclipse.e4.ui.css.swt/src/org/eclipse/e4/ui/css/swt/properties/GradientBackgroundListener.java:73-77` |
| `Display.disposeExec` for a per-Display color cache | `eclipse.platform.ui/bundles/org.eclipse.ui.editors/src/org/eclipse/ui/internal/editors/text/SharedTextColors.java:53-56` |
| `FormLayout` with DLU margins in a wizard page | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/views/markers/QuickFixPage.java:113-117` |
| `SWT.VIRTUAL` `TableViewer` + `ILazyContentProvider` | `eclipse.platform.ui/bundles/org.eclipse.text.quicksearch/src/org/eclipse/text/quicksearch/internal/ui/QuickSearchDialog.java:812-813`, `:1616-1621` |
| `TableViewerColumn` + `EditingSupport` + `TableColumnLayout` | `eclipse.jdt.ui/org.eclipse.jdt.ui/ui refactoring/org/eclipse/jdt/internal/ui/refactoring/IntroduceParameterObjectWizard.java:574-594` |
| `PreferencePage.performDefaults` / `performOk` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/dialogs/AutoSavePreferencePage.java:107-130` |
| UI event pumping helper | `eclipse.platform.ui/tests/org.eclipse.ui.tests.harness/src/org/eclipse/ui/tests/harness/util/UITestUtil.java:154-186` |
| Record with `compareTo` | `eclipse.platform.ui/bundles/org.eclipse.text.quicksearch/src/org/eclipse/text/quicksearch/internal/core/ResourceWalker.java:49-53` |
| Exhaustive switch expression over enum | `eclipse.platform.ui/bundles/org.eclipse.jface/src/org/eclipse/jface/resource/FontRegistry.java:125-130` |

## 9. Java 17 idioms from the repo

```java
private record QItem(double priority, IResource resource) implements Comparable<QItem> {
    @Override
    public int compareTo(QItem other) {
        return Double.compare(other.priority, priority);
    }
}

Font get(FontStyle style) {
    return switch (style) {
        case NORMAL -> getBaseFont();
        case BOLD -> getBoldFont();
        case ITALIC -> getItalicFont();
    };
}

```

- `FontRegistry` uses an exhaustive enum switch with no `default`; add a case when adding an enum constant.
- Pattern `switch` and record patterns need Java 21; keep them out of a `JavaSE-17` bundle. `instanceof` patterns are Java 16+ and safe on 17 (`event.getSelection() instanceof IStructuredSelection selection`).
