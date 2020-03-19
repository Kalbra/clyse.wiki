Function
--------
Add CSS standard colors. [See here](https://www.w3schools.com/cssref/css_colors.asp)

Example
-------
```cpp
#include "core/core.h"
#include "css_color.h"                        //Add CSS standard colors

int main() {

	BarItem Item1;
	Item1.color = CSS_COLOR_LawnGreen;    //Add CSS color Lawn Green 
 	Item1.name  = "Untitled 1";
	Item1.record = 0.2f;

	Diagram myDiagram;
	myDiagram.AddItem(Item1);

 	myDiagram.Run();

	return 0;
}

```