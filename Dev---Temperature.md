## How to use the temperature system.

* **Step one: Make the class implement** `ITempComponent`
* **Step two: Put this method / function somewhere in the class**
[Code](http://pastebin.com/HU5WJ5iQ)

* **Step three: Register the component using** `Arcticraft.arcticraftInstance.tempHandler.addComponent(class);` **in the initialization code within the PlayerTickEvent**


**Example**
LightvalueHandler Class:
[Code](http://pastebin.com/TFCThK20)