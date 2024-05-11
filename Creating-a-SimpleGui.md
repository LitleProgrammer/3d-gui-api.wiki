# Creating a SimpleGui
Creating a gui is easy.

1. You need to create all your components, as you can see here: [creating components]()
2. Create a new SimpleGui 
``` java
SimpleGui gui = new SimpleGui("Some title") 
```
3. Add a text as content
```java
SimpleGui gui = new SimpleGui("Some title")
                .addContent(text)
```
4. Add up to 3 buttons
```java
SimpleGui gui = new SimpleGui("Some title")
                .addButton(button)
```
5. Put everything together and it can look like this
```java
SimpleGui gui = new SimpleGui("Some title")
                .addContent(text)
                .addButton(button)
                .addButton(button2)
                .addButton(button3);
```
6. The last step is to open the the gui to a player
```java
gui.open(player);
```