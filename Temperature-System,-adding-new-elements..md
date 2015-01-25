## How to use the temperature system.

* **Step one: Make the class extend** `ITempComponent`
* **Step two: Put this method / function somewhere in the class**
`@Override
	public float changeTemperature(EntityPlayer player, World world) {
    	return 1.0F / (15.0F / world.getLightBrightness((int)player.posX, (int)player.posY - 1, (int)player.posZ));
	}`

* **Step three: Register the component using** `Arcticraft.arcticraftInstance.tempHandler.addComponent(class);` **in the initialization code within the PlayerTickEvent**


Example

LightvalueHandler Class: