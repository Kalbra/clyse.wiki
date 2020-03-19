Function
--------
Adds [Bar Item](https://github.com/Kalbra/clyse/wiki/Bar-Item) to a Diagram

Example
-------
```cpp
#include "core/core.h"

using namespace std;

int main() {

	BarItem Item1;
	Item1.color = 0xFFFF00;
 	Item1.name  = "Untitled 1";
	Item1.record = 1.0f;

	Diagram myDiagram;
	myDiagram.AddItem(Item1);      //Add Item1 to myDiagram 

 	myDiagram.Run();

	return 0;
}
```