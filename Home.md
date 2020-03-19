# Welcome to the clyse wiki!

Little example
--------------
```cpp
#include "core/core.h"
#include "css_color.h"

using namespace std;

int main() {

	BarItem Item1;
	hello.color = 0x0000FF;
 	hello.name  = "Untitled 1";
	hello.record = 0.2f;

	BarItem Item2;
	hello.color = 0x0000FF;
 	hello.name  = "Untitled 2";
	hello.record = 0.5f;

	BarItem Item3;
	hello.color = 0x0000FF;
 	hello.name  = "Untitled 1";
	hello.record = 0.2f;


	Diagram myDiagram;
	myDiagram.AddItem(Item1);
	myDiagram.AddItem(Item2);
	myDiagram.AddItem(Item3);

 	myDiagram.Run();

	return 0;
}
```