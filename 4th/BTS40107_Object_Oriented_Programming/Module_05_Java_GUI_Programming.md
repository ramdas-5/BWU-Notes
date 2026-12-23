# Module V: GUI Programming in Java (8 Hours)

## 1. AWT vs. Swing (JFC)

| Feature | AWT (`java.awt`) | Swing (`javax.swing`) |
| :--- | :--- | :--- |
| **Weight** | **Heavyweight** (relies on native OS peer components) | **Lightweight** (written purely in Java; OS-independent) |
| **Look & Feel** | Platform-dependent | **Pluggable Look & Feel** (consistent across OS) |
| **Components** | `Frame`, `Button`, `Label`, `TextField` | `JFrame`, `JButton`, `JLabel`, `JTextField`, `JTable` |

---

## 2. Containers, Components & Layout Managers
- **Top-Level Containers:** `JFrame` (main window with title bar), `JDialog`, `JApplet`.
- **Intermediate Containers:** `JPanel` (groups components).
- **Layout Managers:**
  - **`FlowLayout`:** Arranges components left-to-right, wrapping to the next line (default for `JPanel`).
  - **`BorderLayout`:** Divides container into 5 regions: `NORTH`, `SOUTH`, `EAST`, `WEST`, `CENTER` (default for `JFrame`).
  - **`GridLayout`:** Arranges components in an equal-sized $R \times C$ rectangular grid.

---

## 3. Event Delegation Model
1. **Event Source:** Component generating an event (e.g., `JButton`).
2. **Event Object:** Encapsulates event details (e.g., `ActionEvent`, `MouseEvent`, `KeyEvent`).
3. **Event Listener:** Interface implemented to handle the event (`ActionListener` $\to$ `actionPerformed(ActionEvent e)`).

```java
JButton btn = new JButton("Click Me");
btn.addActionListener(e -> System.out.println("Button clicked!"));
```

---

## Quick Revision Checklist
- [ ] Compare AWT vs. Swing and list standard Layout Managers.
- [ ] Explain the Event Delegation Model (Source, Event, Listener) with a `JButton` example.
