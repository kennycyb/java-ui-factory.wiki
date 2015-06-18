h1. Initialize


h2. Initialize when component are created
```
JButton undo;
JButton cut;

@UiInit
void init() {
    undo.setEnabled(false);
    cut.setEnabled(false);
}
```