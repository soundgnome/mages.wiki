![numberLine](https://raw.githubusercontent.com/soundgnome/mages/master/webroot/assets/menuNumberLine.png)

_A configurable number line with draggable/static dot(s).  There may be up to 7 dots colored ROYGBIV_

### Runtime Values
_barGraph.value[]_ - An array of the values of each of the bar graph's bars, left to right

_barGraph.topValue_ - The greatest value on the chart

_barGraph.topSpot_ - The index position of the greatest bar

_barGraph.totalValue_ - The total value of all the bars on the chart

### Properties
_type_ - The type ID for the widget type: 20

_startX_ - The x-position of the widget

_startY_ - The y-position of the widget

_lineOrientation_ - (h/v) The orientation of the line

_lineLength_ - The length in pixels of the line

_min_ - The minimum (left) value for the line

_minLabel_ - (true/false) Label the min value?

_max_ - The maximum (right) value for the line

_maxLabel_ - (true/false) Label the max value?

_interval_ - The numerical interval between the interval marks

_intervalLabel_ - (true/false) Label the interval?

_subDivide_ - The number of subsections per interval (1 for no subdivision)

_dotStartX_ - The starting x-location for the dot group

_dotStartY_ - The starting y-location for the dot group

_dotOrientation_ - The orientation of the dot group

_dotNumber_ - The number of dots in the group

_dotLabel_ - (true/false) Label the dots with letters A-G?

_dotSnapping_ - Snap the dots to the interval marks on the line?