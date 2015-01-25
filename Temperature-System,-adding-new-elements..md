## How to use the temperature system.

* **Step one: Make the class extend** `ITempComponent`
* **Step two: Put this method / function somewhere in the class**


* **Step three: Register the component using** `Arcticraft.arcticraftInstance.tempHandler.addComponent(class);` **in the initialization code within the PlayerTickEvent**


**Example: **

LightvalueHandler Class: