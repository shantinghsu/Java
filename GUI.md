# Java GUI
### Frame: JFrame class
`JFrame frame = new JFrame();`
1. Set size of frame (width & height)
  ```
  final int FRAME_WIDTH = 300;
  final int FRAME_HEIGHT = 400;
  frame.setSize(FRAME_WIDTH, FRAME_HEIGHT);
  ```
2. set title of frame (or omit this step to leave it blank)  
`frame.setTitle("An empty frame");`

3. Set "default close operation" to close the frame and EXIT the program  
`frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);`

4. Make the frame visible  
`frame.setVisible(true);`


### Adding User-Interface Components to a Frame
Panel, button, label,...  
`JPanel panel = new JPanel();`  
`JButton button = new JButton("Words that display on the botton");`  
`JLabel label = new JLabel("Words that display on the label")`  
1. Set up the panel (default position at BorderLayout.CENTER in the frame)
  ```
  panel.add(button);
  panel.add(label);
  ```
2. set up the frame with size, title, closure and visible  


### Event Handling
package: java.awt.event
#### ActionListener: Button  
1. Declare listener
```
public interface ActionListener {
  void actionPerformed(ActionEvent event);
}

public ClickListener implements ActionListener {
  public void actionPerformed(ActionEvent event) {
      // some process after the event happened
  }
}
```
2. Connect to button
```
ActionListener listener = new ClickListener();
button.addActionListener(listener);
```
If the button is clicked, `listener.actionPerformed(event);` is automatically called.


### Text Input
#### JTextField 
```
final int FIELD_WIDTH = 10;
JTextField txtField = new JTextField(FIELD_WIDTH);

txtField.setText("content");
```  
OR

`JTextField txt = new JTextField("content");`

#### JTextArea
```
final int ROWS = 10; // Lines of text
final int COLUMNS = 30; // Characters in each row
JTextArea textArea = new JTextArea(ROWS, COLUMNS);

textArea.setText("content");
textArea.append(); // add text to the end of a text area
```
`textArea.setEditable(false);` use for text field/area display only


### Scroll bars: JScrollPane
Add scroll bars to a text area
`JScrollPane scrollPane = new JScrollPane(textArea);`


### Drawing
1. setColor
2. set graphic shape
#### Extend JComponent 'javax.swing.JComponent'
```
public class ChartComponent extends JComponent
{
   public void paintComponent(Graphics g) // java.awt.Graphics
   {
      Drawing instructions.
   }
}
```
- Filled rectangle: `g.fillRect(x, y, width, height)`
  (x, y) start from top-left corner
- Rectangle outline: `drawRect`
- Filled oval: `fillOval`
- Oval outline: `drawOval`
- String: `drawString("text", x, y)`
  (x, y) basepoint of the first character

#### Color
`Color black = new Color(0, 0, 0)`
`g.setColor(black);`
- Color.BLACK or new Color(0, 0, 0)
- Color.DARK_GRAY or new Color(64, 64, 64)
- Color.GRAY or new Color(128, 128, 128)
- Color.LIGHT_GRAY or new Color(192, 192, 192)
- Color.WHITE or new Color(255, 255, 255)

- Color.RED or new Color(255, 0, 0)
- Color.MAGENTA or new Color(255, 0, 255)
- Color.PINK or new Color(255, 175, 185)

- Color.ORANGE or new Color(255, 200, 0)
- Color.YELLOW or new Color(255, 255, 0)
- Color.GREEN or new Color(0, 255, 0)
  
- Color.BLUE or new Color(0, 0, 255)
- Color.CYAN or new Color(0, 255, 255)
