![textureArea](https://raw.githubusercontent.com/soundgnome/mages/master/webroot/assets/menuTextureArea.png)

_An evaluated texture area_

### Public Texture

_testTexture()_ - Returns a simple graphic texture for debugging purposes

### Properties
_type_ - The type ID for the widget type: 21

_startX_ - The x-position of the widget

_startY_ - The y-position of the widget

_textureExpression_ - The expression to be evaluated at runtime that returns the displayed texture, can be a texture function, or a specific bitmap image

_draggable_ - (0/1) allow the user to drag

_number_ - The value that the texture represents for the purposes of the dragTo boxes.  Although this number may be meaningful to the texture itself (i.e. a texture may use a hiddenNumber to determine the time on a clock, and that minute value can be added to the dragTo box contents when the clock face is dragged it) or the number may simply refer to an index.

_selectable_ - (0/1) allow the user to select

_selectedExpression_ - if selectable, this is evaluated to determine selectableScore()