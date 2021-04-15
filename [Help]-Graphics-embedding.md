If the .wxmx file format is being used embedding files in a wxMaxima project can be done as easily as per drag-and-drop.
But sometimes (for example if an image’s contents might change later on in a session) it is better to tell the file to load the image on evaluation.

# Example
```javascript
show_image("man.png");
```
