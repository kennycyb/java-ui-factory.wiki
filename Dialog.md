# Using JOptionDialog

```java
final MyPanel panel = SwingFactory.create(MyPanel.class);

final String[] options = new String[] { "OK", "Cancel" };
final int option = JOptionPane.showOptionDialog(null, panel, "My Dialog", JOptionPane.NO_OPTION, JOptionPane.PLAIN_MESSAGE, null, options, options[1]);
if (option == 0) // pressing OK button
{
}
```