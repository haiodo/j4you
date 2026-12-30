# Java Swing - Worked Examples

Complete Java 17+ files (Swing is in the JDK, no dependencies). Compiled with
`javac --release 17`, `21`, and `25 -Xlint:all,-serial` on JDK 26. Examples 4 and 10 also
ran headless (`-Djava.awt.headless=true`); GUI windows were not launched (no display or
xvfb). Rules: `../SKILL.md`.

## Common bug -> fix

| Bug | Fix | Example |
|---|---|---|
| UI built or mutated on `main`/worker | create, mutate, show on EDT via `SwingUtilities.invokeLater` | 1 |
| Sleep, HTTP, JDBC, or long compute in a listener | `SwingWorker` or executor; post UI via `process`/`done`/`invokeLater` | 2, 3 |
| `invokeAndWait` called on EDT | throws `Error`; call only from worker or test thread | 10 |
| EDT waits on `Future.get`/latch while worker needs EDT/dialog | never block EDT; show dialog from `done()`/`invokeLater` | 2, 3, 5 |
| Table rows changed off EDT or without `fire*` | rows and `fire*` on EDT; insert with `fireTableRowsInserted` | 4 |
| `setSize` after `pack()`; `null` layout with `setBounds` | layout managers, `pack()`, `setLocationRelativeTo(null)` | 1, 6 |
| `java.util.Timer` touches Swing | `javax.swing.Timer` runs on EDT; stop it on dispose | 7, 9 |
| Swing mixed with JavaFX/SWT | one toolkit; `JFXPanel` only for explicit interop | SKILL |
| `EXIT_ON_CLOSE` on dialog or secondary window | main frame only; dialogs/secondary use `DISPOSE_ON_CLOSE` + `dispose()` | 1, 5, 9 |
| Long-lived model keeps window listener | remove on `windowClosed`, stop timer, no static window caches | 9 |
| Mutable rows shared by worker and EDT | worker returns immutable data; EDT owns model state | 2, 3, 4 |
| `getColumnClass` returns `Object`; view row used as model row | typed classes; `convertRowIndexToModel` with sorters | 4 |

## 1. Minimal JFrame startup

```java
import javax.swing.*;

public final class MinimalFrame {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            try {
                UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
            } catch (ReflectiveOperationException | UnsupportedLookAndFeelException e) {
                throw new IllegalStateException("Cannot set system look and feel", e);
            }
            JLabel message = new JLabel("Hello from Swing", SwingConstants.CENTER);
            message.setBorder(BorderFactory.createEmptyBorder(24, 24, 24, 24));
            var frame = new JFrame("Minimal Swing");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setContentPane(message);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setMinimumSize(frame.getSize());
            frame.setVisible(true);
        });
    }
}
```

## 2. SwingWorker: progress, publish/process, cancel, done

```java
import java.awt.Component;
import java.util.List;
import java.util.concurrent.ExecutionException;
import javax.swing.*;

public final class LoadWorker extends SwingWorker<String, String> {
    static final int STEPS = 10;
    private final Component parent;
    private final JTextArea log;

    LoadWorker(Component parent, JTextArea log, JProgressBar progress) {
        this.parent = parent;
        this.log = log;
        addPropertyChangeListener(e -> {
            if ("progress".equals(e.getPropertyName())) {
                progress.setValue((Integer) e.getNewValue());
            }
        });
    }

    @Override protected String doInBackground() throws Exception {
        for (int step = 1; step <= STEPS && !isCancelled(); step++) {
            Thread.sleep(120); // simulated background work, off the EDT
            publish("step " + step + " of " + STEPS);
            setProgress(step * 100 / STEPS);
        }
        return "Loaded " + STEPS + " steps";
    }

    @Override protected void process(List<String> chunks) {
        assert SwingUtilities.isEventDispatchThread();
        chunks.forEach(chunk -> log.append(chunk + '\n'));
    }

    @Override protected void done() {
        assert SwingUtilities.isEventDispatchThread();
        if (isCancelled()) {
            log.append("Cancelled\n");
            return;
        }
        try {
            log.append(get() + "\n");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            log.append("Interrupted\n");
        } catch (ExecutionException e) {
            Throwable cause = e.getCause();
            String message = cause.getMessage() != null ? cause.getMessage() : cause.toString();
            log.append("Failed: " + message + '\n');
            JOptionPane.showMessageDialog(parent, message, "Load failed", JOptionPane.ERROR_MESSAGE);
        }
    }
}
```

On the EDT create a new `LoadWorker(frame, log, progress)` per run and call `execute()`; wire Cancel to `worker.cancel(true)`.

## 3. ExecutorService + invokeLater with error dialog

```java
import java.awt.*;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import javax.swing.*;

public final class ExecutorUpdate {
    private final JFrame frame;
    private final JTextField nameField;
    private final JLabel status;
    private final JButton load;
    private final ExecutorService executor = Executors.newSingleThreadExecutor();

    ExecutorUpdate(JFrame frame, JTextField nameField, JLabel status, JButton load) {
        this.frame = frame;
        this.nameField = nameField;
        this.status = status;
        this.load = load;
    }

    void load() {
        if (!SwingUtilities.isEventDispatchThread()) {
            throw new IllegalStateException("load must run on the EDT");
        }
        String name = nameField.getText().strip();
        load.setEnabled(false);
        status.setText("Loading...");
        executor.submit(() -> {
            try {
                showResult(loadGreeting(name));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                showError("Interrupted");
            } catch (RuntimeException e) {
                showError(e.getMessage() != null ? e.getMessage() : e.toString());
            }
        });
    }

    void close() {
        executor.shutdownNow();
    }

    private void showResult(String greeting) {
        SwingUtilities.invokeLater(() -> {
            if (!frame.isDisplayable()) return;
            status.setText(greeting);
            load.setEnabled(true);
        });
    }

    private void showError(String message) {
        SwingUtilities.invokeLater(() -> {
            if (!frame.isDisplayable()) return;
            status.setText("Failed: " + message);
            load.setEnabled(true);
            JOptionPane.showMessageDialog(frame, message, "Error", JOptionPane.ERROR_MESSAGE);
        });
    }

    private static String loadGreeting(String name) throws InterruptedException {
        Thread.sleep(300); // simulated network or database call, off the EDT
        if (name.isBlank()) throw new IllegalArgumentException("Name is required");
        return "Hello, " + name + "!";
    }
}
```

Build on the EDT; wire the button to `update.load()` and `windowClosed` to `update.close()`.

## 4. AbstractTableModel with record rows + TableRowSorter

```java
import java.util.ArrayList;
import java.util.List;
import javax.swing.*;
import javax.swing.table.*;

public final class OrderTableDemo {
    record Order(int id, String customer, boolean paid, int totalCents) {
    }

    static final class OrderTableModel extends AbstractTableModel {
        private static final String[] COLUMNS = {"ID", "Customer", "Paid", "Total (cents)"};
        private final List<Order> rows = new ArrayList<>();

        void add(Order order) {
            int index = rows.size();
            rows.add(order);
            fireTableRowsInserted(index, index);
        }

        @Override public int getRowCount() { return rows.size(); }
        @Override public int getColumnCount() { return COLUMNS.length; }
        @Override public String getColumnName(int column) { return COLUMNS[column]; }

        @Override public Class<?> getColumnClass(int column) {
            return switch (column) {
                case 0, 3 -> Integer.class;
                case 2 -> Boolean.class;
                default -> String.class;
            };
        }

        @Override public Object getValueAt(int row, int column) {
            var order = rows.get(row);
            return switch (column) {
                case 0 -> order.id();
                case 1 -> order.customer();
                case 2 -> order.paid();
                case 3 -> order.totalCents();
                default -> throw new IndexOutOfBoundsException("column " + column);
            };
        }
    }

    public static void main(String[] args) throws Exception {
        SwingUtilities.invokeAndWait(() -> {
            var model = new OrderTableModel();
            var table = new JTable(model);
            table.setRowSorter(new TableRowSorter<>(model));
            model.add(new Order(101, "Ada", false, 12500));
            model.add(new Order(102, "Grace", true, 4200));
            model.add(new Order(103, "Linus", false, 9900));
            table.getRowSorter().setSortKeys(List.of(new RowSorter.SortKey(3, SortOrder.DESCENDING)));
            if (!table.getValueAt(0, 0).equals(101) || !table.getValueAt(2, 0).equals(102)) {
                throw new AssertionError("numeric sort failed");
            }
        });
    }
}
```

## 5. Modal JDialog with validation, OK/Cancel, ESC and Enter

```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public final class ValidatedDialog {
    static String askName(JFrame owner) {
        if (!SwingUtilities.isEventDispatchThread()) {
            throw new IllegalStateException("askName must run on the EDT");
        }
        var result = new String[1];
        var nameField = new JTextField(18);
        var error = new JLabel(" ");
        var ok = new JButton("OK");
        var cancel = new JButton("Cancel");
        var dialog = new JDialog(owner, "Edit name", true);
        dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);

        ok.addActionListener(e -> {
            String name = nameField.getText().strip();
            if (name.isEmpty()) {
                error.setText("Name is required");
                nameField.requestFocusInWindow();
                return;
            }
            result[0] = name;
            dialog.dispose();
        });
        nameField.addActionListener(e -> ok.doClick());
        cancel.addActionListener(e -> dialog.dispose());

        var fields = new JPanel(new BorderLayout(4, 4));
        fields.add(new JLabel("Name:"), BorderLayout.NORTH);
        fields.add(nameField, BorderLayout.CENTER);
        fields.add(error, BorderLayout.SOUTH);
        var buttons = new JPanel(new FlowLayout(FlowLayout.RIGHT));
        buttons.add(cancel);
        buttons.add(ok);
        var content = new JPanel(new BorderLayout(8, 8));
        content.setBorder(BorderFactory.createEmptyBorder(12, 12, 12, 12));
        content.add(fields, BorderLayout.CENTER);
        content.add(buttons, BorderLayout.SOUTH);
        dialog.setContentPane(content);

        JRootPane root = dialog.getRootPane();
        root.setDefaultButton(ok);
        root.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW)
                .put(KeyStroke.getKeyStroke(KeyEvent.VK_ESCAPE, 0), "cancel");
        root.getActionMap().put("cancel", new AbstractAction() {
            @Override public void actionPerformed(ActionEvent e) {
                dialog.dispose();
            }
        });

        dialog.pack();
        dialog.setLocationRelativeTo(owner);
        dialog.setVisible(true);
        return result[0];
    }
}
```

Call from an EDT action: `String name = ValidatedDialog.askName(owner);`; `null` means cancelled or closed.

## 6. GridBagLayout form helper

```java
import java.awt.*;
import javax.swing.*;

public final class GridBagForm {
    static JPanel createForm() {
        var form = new JPanel(new GridBagLayout());
        form.setBorder(BorderFactory.createEmptyBorder(12, 12, 12, 12));
        var gbc = new GridBagConstraints();
        addRow(form, gbc, 0, "Name:", new JTextField(18));
        addRow(form, gbc, 1, "Email:", new JTextField(18));
        form.revalidate();
        form.repaint();
        return form;
    }

    static void addRow(JPanel form, GridBagConstraints gbc, int row, String label, JComponent field) {
        gbc.gridx = 0;
        gbc.gridy = row;
        gbc.weightx = 0;
        gbc.fill = GridBagConstraints.NONE;
        gbc.anchor = GridBagConstraints.LINE_END;
        gbc.insets = new Insets(4, 4, 4, 4);
        form.add(new JLabel(label), gbc);

        gbc.gridx = 1;
        gbc.weightx = 1;
        gbc.fill = GridBagConstraints.HORIZONTAL;
        gbc.anchor = GridBagConstraints.LINE_START;
        form.add(field, gbc);
    }
}
```

Call `GridBagForm.createForm()` on the EDT and add the returned panel to a frame.

## 7. javax.swing.Timer animation and status update

```java
import java.awt.*;
import javax.swing.*;

public final class TimerAnimation {
    static Timer start(DotPanel canvas, JLabel status) {
        var timer = new Timer(50, e -> {
            assert SwingUtilities.isEventDispatchThread();
            canvas.advance();
            status.setText("tick " + canvas.tick());
        });
        timer.start();
        return timer;
    }

    static final class DotPanel extends JPanel {
        private static final Color DOT = new Color(0x2F6FEB);
        private int tick;

        DotPanel() {
            setPreferredSize(new Dimension(360, 120));
        }

        void advance() {
            tick++;
            repaint();
        }

        int tick() {
            return tick;
        }

        @Override protected void paintComponent(Graphics g) {
            super.paintComponent(g);
            Graphics2D g2 = (Graphics2D) g.create();
            try {
                g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
                int span = Math.max(1, getWidth() - 44);
                g2.setColor(DOT);
                g2.fillOval(20 + Math.floorMod(tick * 4, span), getHeight() / 2 - 12, 24, 24);
            } finally {
                g2.dispose();
            }
        }
    }
}
```

Call `TimerAnimation.start(canvas, status)` on the EDT; keep the returned `Timer` to stop it on dispose.

## 8. One Action shared by menu, toolbar, and key binding

```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public final class ActionDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            var count = new JLabel("Count: 0", SwingConstants.CENTER);
            Action increment = new AbstractAction("Increment") {
                private int value;

                @Override public void actionPerformed(ActionEvent e) {
                    count.setText("Count: " + ++value);
                }
            };
            increment.putValue(Action.SHORT_DESCRIPTION, "Add one to the counter");

            var menu = new JMenu("Edit");
            menu.add(new JMenuItem(increment));
            var menuBar = new JMenuBar();
            menuBar.add(menu);
            var toolBar = new JToolBar();
            toolBar.add(increment);

            var frame = new JFrame("Shared Action demo");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setJMenuBar(menuBar);
            frame.add(toolBar, BorderLayout.NORTH);
            frame.add(count, BorderLayout.CENTER);

            KeyStroke shortcut = KeyStroke.getKeyStroke(
                    KeyEvent.VK_I, Toolkit.getDefaultToolkit().getMenuShortcutKeyMaskEx());
            JRootPane root = frame.getRootPane();
            root.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW).put(shortcut, "increment");
            root.getActionMap().put("increment", increment);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
```

`increment.setEnabled(false)` disables the menu item and toolbar button together.

## 9. Listener cleanup and dispose without leaks

```java
import java.awt.*;
import java.awt.event.*;
import java.beans.*;
import javax.swing.*;

public final class LeakSafeWindow {
    static final class SharedModel {
        private final PropertyChangeSupport changes = new PropertyChangeSupport(this);
        private String status = "idle";

        void addStatusListener(PropertyChangeListener listener) {
            changes.addPropertyChangeListener("status", listener);
        }

        void removeStatusListener(PropertyChangeListener listener) {
            changes.removePropertyChangeListener("status", listener);
        }

        void setStatus(String status) {
            if (!SwingUtilities.isEventDispatchThread()) {
                throw new IllegalStateException("setStatus must run on the EDT");
            }
            String old = this.status;
            this.status = status;
            changes.firePropertyChange("status", old, status);
        }
    }

    public static void main(String[] args) {
        var model = new SharedModel();
        SwingUtilities.invokeLater(() -> open(model));
    }

    static void open(SharedModel model) {
        var status = new JLabel("Status: idle");
        var close = new JButton("Close");
        var frame = new JFrame("Leak-safe window");
        frame.setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);

        close.addActionListener(e -> frame.dispose());
        PropertyChangeListener modelListener = e -> status.setText("Status: " + e.getNewValue());
        model.addStatusListener(modelListener);

        int[] ticks = {0};
        var timer = new Timer(1000, e -> model.setStatus("tick " + ++ticks[0]));
        frame.addWindowListener(new WindowAdapter() {
            @Override public void windowClosed(WindowEvent e) {
                timer.stop();
                model.removeStatusListener(modelListener);
            }
        });

        frame.add(status, BorderLayout.CENTER);
        frame.add(close, BorderLayout.SOUTH);
        frame.pack();
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
        timer.start();
    }
}
```

## 10. Headless model test with an EDT assertion

```java
import java.awt.GraphicsEnvironment;
import java.util.ArrayList;
import java.util.List;
import javax.swing.SwingUtilities;
import javax.swing.table.AbstractTableModel;

public final class HeadlessModelCheck {
    record Row(String name, boolean done) {
    }

    static final class RowModel extends AbstractTableModel {
        private final List<Row> rows = new ArrayList<>();

        void add(Row row) {
            int index = rows.size();
            rows.add(row);
            fireTableRowsInserted(index, index);
        }

        @Override public int getRowCount() { return rows.size(); }
        @Override public int getColumnCount() { return 2; }
        @Override public Class<?> getColumnClass(int column) {
            return column == 1 ? Boolean.class : String.class;
        }

        @Override public Object getValueAt(int row, int column) {
            Row value = rows.get(row);
            return column == 0 ? value.name() : value.done();
        }
    }

    public static void main(String[] args) throws Exception {
        if (!GraphicsEnvironment.isHeadless()) {
            throw new IllegalStateException("Run with -Djava.awt.headless=true");
        }
        SwingUtilities.invokeAndWait(() -> {
            check(SwingUtilities.isEventDispatchThread(), "run on EDT");
            var model = new RowModel();
            model.add(new Row("write", false));
            model.add(new Row("review", true));
            check(model.getRowCount() == 2, "row count");
            check(model.getColumnClass(1) == Boolean.class, "typed column");
            check("review".equals(model.getValueAt(1, 0)), "row value");
            check(Boolean.TRUE.equals(model.getValueAt(1, 1)), "done flag");
        });
        System.out.println("OK: model and EDT checks passed headless");
    }

    private static void check(boolean condition, String message) {
        if (!condition) throw new AssertionError(message);
    }
}
```
