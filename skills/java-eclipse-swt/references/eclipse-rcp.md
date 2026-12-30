# Eclipse RCP and Workbench - worked examples

Checked against Eclipse sources (Dec 2026); paths relative to `/Users/haiodo/Develop/repos`. Snippets are illustrative; compile against your target. Imports omitted except non-obvious. See `SKILL.md`.

## 1. Bundle manifest, BREE, release gate

```text
Manifest-Version: 1.0
Bundle-ManifestVersion: 2
Bundle-SymbolicName: com.example.views;singleton:=true
Bundle-Version: 1.0.0.qualifier
Bundle-RequiredExecutionEnvironment: JavaSE-17
Require-Bundle: org.eclipse.ui,
 org.eclipse.core.runtime
Import-Package: jakarta.inject
Bundle-ActivationPolicy: lazy
Automatic-Module-Name: com.example.views
```

- `Bundle-RequiredExecutionEnvironment` is the compile contract. It can lag the Eclipse release line: local `eclipse.jdt.core` has `JavaSE-17` (`eclipse.jdt.core/org.eclipse.jdt.core/META-INF/MANIFEST.MF:51`), while `eclipse.platform.swt` (`bundles/org.eclipse.swt/META-INF/MANIFEST.MF:26`) and `org.eclipse.jface` (`bundles/org.eclipse.jface/META-INF/MANIFEST.MF:41`) have `JavaSE-21`.
- Use version ranges on `Require-Bundle`/`Import-Package` as sibling bundles do. Prefer `Import-Package` for loose coupling, `Require-Bundle` where the project already does; never export internal packages.
- `Bundle-ActivationPolicy: lazy` avoids eager activation. No static state in an activator; close resources in lifecycle methods or the owning part.

Release gate (verified Dec 2026; pin the target platform to the baseline):

| Java baseline | Eclipse / SWT |
|---|---|
| Java 17 | Eclipse up to 4.38 (2025-12); SWT 3.132 or earlier (BREE JavaSE-17) |
| Java 21 | Eclipse 4.39 (2026-03) to 4.41 (2026-09); SWT 3.133+ has BREE JavaSE-21 |
| Java 25 | Eclipse 4.42+ (2026-12) |

Eclipse 4.38 (2025-12) still ships BREE JavaSE-17 bundles: SWT 3.132, JFace 3.38.100, and ui.workbench 3.137 are JavaSE-17; 53 of 54 platform.ui bundles are 17. Verify release notes and BREE before claiming compatibility. Tycho resolves against the target platform in `.target` or the parent/Tycho configuration; a Java 17 bundle cannot consume SWT 3.133+ or Eclipse 4.39+ artifacts requiring Java 21. Check `pom.xml` (`maven.compiler.release`, parent version, `tycho-surefire-plugin`) and pin the matching target.

**API tooling.** Bundles with `.settings/org.eclipse.pde.api.tools.prefs` fail the build on removed or incompatible API (for example `API_COMPONENT_ELEMENT_TYPE_REMOVED_API_TYPE=Error`). New public API needs Javadoc and `@since`; internal packages stay unexported or marked `x-internal:=true` / `x-friends:="..."` in `Export-Package`. Do not widen visibility, add public members to exported types, or export packages by accident. Intentional API changes update the API baseline explicitly.

## 2. Commands, handlers, plugin.xml

```xml
<extension point="org.eclipse.ui.commands">
  <command id="com.example.commands.sayHello" name="Say Hello"
           categoryId="com.example.category"/>
</extension>

<extension point="org.eclipse.ui.handlers">
  <handler class="com.example.handlers.SayHelloHandler"
           commandId="com.example.commands.sayHello">
    <enabledWhen>
      <count value="+"/>
    </enabledWhen>
    <activeWhen>
      <with variable="activePart">
        <instanceof value="com.example.views.MainView"/>
      </with>
    </activeWhen>
  </handler>
</extension>

<extension point="org.eclipse.ui.menus">
  <menuContribution locationURI="menu:org.eclipse.ui.main.menu">
    <command commandId="com.example.commands.sayHello" label="Say Hello" style="push">
      <visibleWhen checkEnabled="false">
        <with variable="activePart">
          <instanceof value="com.example.views.MainView"/>
        </with>
      </visibleWhen>
    </command>
  </menuContribution>
</extension>
```

- `enabledWhen` enables the handler; `activeWhen` selects the part/context; `visibleWhen` controls menu/toolbar visibility. Expressions are `org.eclipse.core.expressions` (`with`, `instanceof`, `count`, `iterate`, `test`).
- Real: `eclipse.platform.ui/bundles/org.eclipse.ui.ide/plugin.xml:2208-2228` (`enabledWhen` + `activeWhen`), `:1859-1883` (`visibleWhen` with `and`/`or`/`with`/`test`). Real view registration: `eclipse.platform.ui/bundles/org.eclipse.ui.ide/plugin.xml:732-744`.
- Keep command/view IDs in a constants class or `IWorkbenchCommandConstants`; match `id` and `class` exactly.

Classic handler (thin, delegates to a service):

```java
public final class SayHelloHandler extends AbstractHandler {
    @Override
    public Object execute(ExecutionEvent event) throws ExecutionException {
        IWorkbenchWindow window = HandlerUtil.getActiveWorkbenchWindow(event);
        if (window == null) {
            return null;
        }
        ISelection selection = HandlerUtil.getCurrentSelection(event);
        if (selection instanceof IStructuredSelection structured) {
            // adapt selection, call a service, open a dialog or schedule a Job
        }
        return null;
    }
}
```

`HandlerUtil` (real: `BuildProjectHandler.java:30-52`): `getActiveWorkbenchWindow(event)`, `getActiveWorkbenchWindowChecked(event)`, `getCurrentSelection(event)`, `getActivePart(event)`, `getActiveEditorInput(event)`. Return `null` unless the command defines a return value. Never block in `execute`; schedule a `Job` or run an `IRunnableWithProgress` with a progress dialog.

e4 annotated handler (does not need to extend `AbstractHandler`):

```java
public final class SayHelloE4Handler {
    @Execute
    public void execute(@Named(IServiceConstants.ACTIVE_SHELL) Shell shell, HelloService service) {
        service.greet(shell);
    }

    @CanExecute
    public boolean canExecute(@Optional Display display) {
        return display != null && !display.isDisposed();
    }
}
```

Imports: `@Execute`, `@CanExecute`, `@Optional` from `org.eclipse.e4.core.di.annotations`; `@Named` from `jakarta.inject`; `IServiceConstants` from `org.eclipse.e4.ui.services`. Real: `OpenPreferenceDialogHandler.java:34` (`@Execute` with `@Named(IServiceConstants.ACTIVE_SHELL) Shell`), `ArrangeWindowHandler.java:29` (`@CanExecute` with `@Optional Display`). The workbench bridges classic and e4 handlers in `E4HandlerProxy.java:67-85` (`@CanExecute`, `@Execute` taking `IEclipseContext`, optional `@Named` parameters, optional trigger/static context).

## 3. Views and e4 parts

### Classic ViewPart

```java
public final class HelloView extends ViewPart {
    public static final String ID = "com.example.views.hello";
    private TableViewer viewer;
    private String filterText = "";

    @Override
    public void init(IViewSite site, IMemento memento) throws PartInitException {
        super.init(site, memento);
        if (memento != null) {
            filterText = memento.getString("filter");
        }
    }

    @Override
    public void createPartControl(Composite parent) {
        viewer = new TableViewer(parent, SWT.BORDER | SWT.FULL_SELECTION);
        // configure providers, layout, input, selection listeners
    }

    @Override
    public void setFocus() {
        if (viewer != null && !viewer.getControl().isDisposed()) {
            viewer.getControl().setFocus();
        }
    }

    @Override
    public void saveState(IMemento memento) {
        super.saveState(memento);
        memento.putString("filter", filterText);
    }

    @Override
    public void dispose() {
        // cancel jobs, remove listeners, stop provider work
        super.dispose();
    }
}
```

- `createPartControl(Composite)` builds the UI; `setFocus()` sends focus to the main control; `dispose()` releases jobs/listeners. The workbench disposes the control tree; do not dispose widgets owned by `parent`.
- Save UI state in `saveState(IMemento)` and restore in `init(IViewSite, IMemento)` (`getString`, `getInteger`, `getBoolean`). Never keep static widget references. Real lifecycle methods: `ExtendedMarkersView.java:472` (`createPartControl`), `:642` (`dispose`), `:1101` (`init`), `:1332` (`saveState`), `:1390` (`setFocus`).
- An editor uses `EditorPart` (`createPartControl`, `init`, `setFocus`, `doSave`, `isDirty`, `isSaveAsAllowed`); keep document/model logic out of the editor widget code.

### e4 part with annotations

```java
public final class HelloPart {
    @Inject
    private HelloService service;
    @Inject
    @Optional
    private ESelectionService selectionService;
    private TableViewer viewer;

    @PostConstruct
    public void createPartControl(Composite parent) {
        viewer = new TableViewer(parent, SWT.BORDER | SWT.FULL_SELECTION);
        // configure providers and input
    }

    @Focus
    public void setFocus() {
        if (viewer != null && !viewer.getControl().isDisposed()) {
            viewer.getControl().setFocus();
        }
    }
}
```

- `@PostConstruct` (`jakarta.annotation.PostConstruct`) creates the UI; `@Inject` (`jakarta.inject.Inject`) supplies services (`ESelectionService`, `IProgressService`, etc.); `@Focus` (`org.eclipse.e4.ui.di.Focus`) handles focus; `@Optional` (`org.eclipse.e4.core.di.annotations.Optional`) marks optional injections.
- Real: `eclipse.platform.ui/bundles/org.eclipse.e4.ui.progress/src/org/eclipse/e4/ui/progress/ProgressView.java:36-77` has `@Inject ESelectionService`, `@PostConstruct createPartControl(Composite, ...)`, `@Focus setFocus()`.
- Parts in `*.e4xmi` reference the class via `contributionURI="bundleclass://<bundle>/<class>"`; check the e4xmi ID and plugin.xml view registration.

## 4. Jobs, rules, families, cancel

```java
public final class RefreshJob extends Job {
    public static final Object FAMILY = new Object();
    private final IProject project;

    public RefreshJob(IProject project) {
        super("Refresh " + project.getName());
        this.project = project;
    }

    @Override
    public boolean belongsTo(Object family) {
        return family == FAMILY;
    }

    @Override
    protected IStatus run(IProgressMonitor monitor) {
        SubMonitor progress = SubMonitor.convert(monitor, 2);
        if (progress.isCanceled()) {
            return Status.CANCEL_STATUS;
        }
        // work on the project; no UI access
        progress.split(1);
        return Status.OK_STATUS;
    }
}
```

Scheduling and cancelling:

```java
IResourceRuleFactory rules = ResourcesPlugin.getWorkspace().getRuleFactory();
ISchedulingRule rule = MultiRule.combine(new ISchedulingRule[] {
        rules.createRule(project),
        rules.modifyRule(project),
        rules.charsetRule(project) });
RefreshJob job = new RefreshJob(project);
job.setRule(rule);
job.setUser(true); // show in the Progress view, allow cancel
job.schedule();

// in the view/part dispose():
Job.getJobManager().cancel(RefreshJob.FAMILY);
```

- A workspace-modifying job must own a scheduling rule for every resource it touches. Real: `AbstractResourcesOperation.java:278-289` combines `createRule`, `modifyRule`, and `charsetRule` with `MultiRule.combine`; `CleanDialog.java:186-189` calls `setRule(buildRule())`, `setUser(true)`, and schedules a `WorkspaceJob`.
- Builds use the workspace build rule: `ResourcesPlugin.getWorkspace().getRuleFactory().buildRule()` (real: `CleanDialog.java:154-189`). Other jobs that only touch one file can use `rules.modifyRule(resource)`.
- `setUser(true)` makes the job visible with a cancel button; system/background jobs can use `setSystem(true)` (real: `CachedMarkerBuilder.java:272-276`).
- Give every view-owned job a family via `belongsTo(Object family)`; in `dispose`, call `Job.getJobManager().cancel(family)` (real: `CachedMarkerBuilder.java:131-134`) and cancel individual jobs. Check `monitor.isCanceled()` and use `SubMonitor.split` so cancellation is responsive. Do not touch widgets from `run`; schedule with `asyncExec`.
- `WorkspaceJob` overrides `runInWorkspace(IProgressMonitor)` and is for workspace edits; `UIJob` runs on the UI thread but still must not block it.
- Need a rule outside a job? Use `JobManager.beginRule` / `endRule` with `finally` (real: `ContentTypeDecorator.java:64-70`):

```java
Job.getJobManager().beginRule(file, null);
try {
    file.refreshLocal(IResource.DEPTH_ZERO, null);
} finally {
    Job.getJobManager().endRule(file);
}
```

`beginRule` can block waiting for other jobs; do not call it from the UI thread for long operations, and never nest rules in the wrong order.

## 5. Multi-resource edits: WorkspaceModifyOperation, SubMonitor, MultiStatus

Real: `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/wizards/datatransfer/WizardProjectsImportPage.java:1273-1308`.

```java
WorkspaceModifyOperation op = new WorkspaceModifyOperation() {
    @Override
    protected void execute(IProgressMonitor monitor)
            throws CoreException, InvocationTargetException, InterruptedException {
        SubMonitor progress = SubMonitor.convert(monitor, projects.size());
        MultiStatus status = new MultiStatus("com.example.plugin", 0, "Import projects");
        for (IProject project : projects) {
            if (progress.isCanceled()) {
                throw new InterruptedException();
            }
            try {
                project.create(progress.split(1));
                project.open(progress.split(1));
            } catch (CoreException e) {
                status.add(e.getStatus()); // keep going; report all failures at the end
            }
        }
        if (!status.isOK()) {
            throw new InvocationTargetException(new CoreException(status));
        }
    }
};
try {
    container.run(true, true, op); // IRunnableContext/JFace Wizard container: fork, cancelable
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
} catch (InvocationTargetException e) {
    Throwable cause = e.getTargetException();
    IStatus status = cause instanceof CoreException ce ? ce.getStatus()
            : new Status(IStatus.ERROR, "com.example.plugin", 0, "Import failed", cause);
    ErrorDialog.openError(shell, "Import failed", null, status);
}
```

- The no-arg `WorkspaceModifyOperation()` uses the workspace root as its scheduling rule (`WorkspaceModifyOperation.java:63-65`); pass a narrower `ISchedulingRule` to `super(rule)` when touching only some projects.
- `SubMonitor.convert(monitor, work)` + `split(n)` reports progress and checks cancellation; `execute` declares `CoreException`, `InvocationTargetException`, `InterruptedException`.
- Use `MultiStatus` to collect partial failures and show them with `ErrorDialog` or `StatusManager`; throwing on the first error hides the rest. Real code accumulates `status.add(...)`, throws `new InvocationTargetException(new CoreException(status))` (`WizardProjectsImportPage.java:1276-1285`), then opens `ErrorDialog` (`:1296-1308`).
- `WorkspaceModifyOperation.run` calls `workspace.run(runnable, rule, IResource.NONE, monitor)` (`WorkspaceModifyOperation.java:131-132`). While owning a scheduling rule, do not fork threads that inherit it; `threadChange` throws `IllegalStateException` (`:150-165`).

## 6. Preferences, listeners, markers, resources

```java
// Resource change listener: add with the event mask, remove in dispose
private final IResourceChangeListener resourceListener = event -> {
    // inspect event.getDelta(); no long work on the notification thread
};
void start() {
    ResourcesPlugin.getWorkspace().addResourceChangeListener(
            resourceListener, IResourceChangeEvent.POST_CHANGE);
}
void dispose() {
    ResourcesPlugin.getWorkspace().removeResourceChangeListener(resourceListener);
}

// Preference listener on a node; remove the same listener in dispose
IEclipsePreferences prefs = InstanceScope.INSTANCE.getNode("com.example.plugin");
IEclipsePreferences.IPreferenceChangeListener prefListener = event -> { /* update UI or cache */ };
prefs.addPreferenceChangeListener(prefListener);
// dispose: prefs.removePreferenceChangeListener(prefListener);
```

- Real add/remove pairs: `WorkbenchActionBuilder.java:357` and `:847` for `IResourceChangeListener`; `:313-314` and `:838` for `InstanceScope.INSTANCE.getNode(ResourcesPlugin.PI_RESOURCES)` preference listener. `PreferenceStore` is the higher-level API used by preference pages (`AutoSavePreferencePage.java:107-130`).
- Resource change listeners run on a workspace notification thread; do not touch widgets there. Schedule a refresh on the UI thread with `asyncExec` / `Throttler`.
- Markers (only when the project works with problem markers):

```java
IMarker marker = file.createMarker(IMarker.PROBLEM);
marker.setAttribute(IMarker.SEVERITY, IMarker.SEVERITY_ERROR);
marker.setAttribute(IMarker.MESSAGE, "Missing configuration");
```

- Workspace/project rules: batch edits via `WorkspaceModifyOperation` or `IWorkspace.run(...)` (`IWorkspaceRunnable`); create/modify/delete/refresh/close resources in `Job`/`WorkspaceJob` under the matching rule; refresh with `refreshLocal(IResource.DEPTH_INFINITE, monitor)`. Never mutate or refresh resources from UI listeners; `IWorkspace`/`IProject`/`IResource` calls belong off the UI thread.
- Undoable resource operations (`org.eclipse.ui.ide.undo`, `AbstractResourcesOperation`) are only worth using when the product already exposes undo for workspace edits; otherwise keep operations simple and tested.

## 7. Tests in Tycho / plugin projects

- UI tests run in an Eclipse workbench; Tycho surefire is configured with `tycho-surefire.useUIHarness=true` and `tycho-surefire.useUIThread=true` in local `eclipse.platform.ui/pom.xml:30-31`. Run the project's build (`mvn verify` or `./mvnw verify` when a wrapper exists).
- Use the workbench Display: `Display display = PlatformUI.getWorkbench().getDisplay();`. Do not create a second `Display` in a running workbench.
- Drain UI events with `UITestUtil.processEvents()` (`while (display.readAndDispatch())`, `eclipse.platform.ui/tests/org.eclipse.ui.tests.harness/src/org/eclipse/ui/tests/harness/util/UITestUtil.java:154-158`) and wait with a timeout on a condition; the `processEventsUntil` helper is in `swt-jface.md`. Never use a fixed sleep for a known UI event.
- Wait for a job you own with `job.join()`; for all jobs use `Job.getJobManager().isIdle()` in a timeout loop while pumping the UI, as `UITestUtil.waitForJobs` does (`:198-212`). Cancel jobs in test cleanup.
- Test model, rules, handlers (with mocked `ExecutionEvent`/`HandlerUtil` inputs), workspaces, and content providers headless with JUnit 5. Use `@TempDir` for files and temporary project locations; clean real workspace projects created by tests. Use SWTBot only if the project already depends on it.
- Real harness: `eclipse.platform.ui/tests/org.eclipse.ui.tests.harness/src/org/eclipse/ui/tests/harness/util/UITestUtil.java:154-212`; tests live under `eclipse.platform.ui/tests/org.eclipse.ui.tests*`.

## 8. Real repo examples (file:line)

| Pattern | Location |
|---|---|
| BREE JavaSE-17 vs JavaSE-21 | `eclipse.jdt.core/org.eclipse.jdt.core/META-INF/MANIFEST.MF:51`; `eclipse.platform.swt/bundles/org.eclipse.swt/META-INF/MANIFEST.MF:26`; `eclipse.platform.ui/bundles/org.eclipse.jface/META-INF/MANIFEST.MF:41` |
| API tooling errors configured | `eclipse.jdt.core/org.eclipse.jdt.core/.settings/org.eclipse.pde.api.tools.prefs` |
| Handler extension with `enabledWhen` / `activeWhen` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/plugin.xml:2208-2228` |
| Menu `visibleWhen` with expressions | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/plugin.xml:1859-1883` |
| `AbstractHandler` + `HandlerUtil` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/handlers/BuildProjectHandler.java:30-52` |
| e4 `@Execute` / `@CanExecute` bridge | `eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/handlers/E4HandlerProxy.java:67-85` |
| e4 `@Execute` with `@Named` shell | `eclipse.platform.ui/bundles/org.eclipse.e4.ui.progress/src/org/eclipse/e4/ui/progress/OpenPreferenceDialogHandler.java:34` |
| e4 `@CanExecute` with `@Optional` | `eclipse.platform.ui/bundles/org.eclipse.e4.ui.workbench.renderers.swt.cocoa/src/org/eclipse/e4/ui/workbench/renderers/swt/cocoa/ArrangeWindowHandler.java:29` |
| e4 part `@Inject` / `@PostConstruct` / `@Focus` | `eclipse.platform.ui/bundles/org.eclipse.e4.ui.progress/src/org/eclipse/e4/ui/progress/ProgressView.java:36-77` |
| `ViewPart` lifecycle (`createPartControl`, `dispose`, `init`, `saveState`, `setFocus`) | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/views/markers/ExtendedMarkersView.java:472-665`, `:1101-1105`, `:1332-1345`, `:1390` |
| `WorkspaceJob` rule, `setUser(true)`, family | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/dialogs/CleanDialog.java:154-189` |
| Cancel job family in dispose | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/views/markers/CachedMarkerBuilder.java:131-134` |
| Create/modify/charset rules + `MultiRule.combine` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/ide/undo/AbstractResourcesOperation.java:270-289` |
| `JobManager.beginRule` / `endRule` in `finally` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/ContentTypeDecorator.java:64-70` |
| `WorkspaceModifyOperation` + `SubMonitor.split` + `MultiStatus` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/wizards/datatransfer/WizardProjectsImportPage.java:1273-1308` |
| Resource / preference listener add/remove | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/WorkbenchActionBuilder.java:313-314`, `:357`, `:838`, `:847` |
| Preference page `performDefaults` / `performOk` | `eclipse.platform.ui/bundles/org.eclipse.ui.ide/src/org/eclipse/ui/internal/ide/dialogs/AutoSavePreferencePage.java:107-130` |
| Tycho surefire UI harness flags | `eclipse.platform.ui/pom.xml:30-31` |
| UI test event pumping / job waiting | `eclipse.platform.ui/tests/org.eclipse.ui.tests.harness/src/org/eclipse/ui/tests/harness/util/UITestUtil.java:154-212` |
