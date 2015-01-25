## How to use the temperature system.

* **Step one: ** Make the class extend **`ITempComponent`**
* **Step two: ** Put this method / function somewhere in the class **`    @Override
	public float changeTemperature(EntityPlayer player, World world) {
    	return 0;
	}`**

* **Step three: ** Register the component using **`Arcticraft.arcticraftInstance.tempHandler.addComponent(class);` in the initialization code within the PlayerTickEvent**


**Example: **

LightvalueHandler Class:
`package net.arcticraft.temperature.handlers;

import net.arcticraft.temperature.ITempComponent;
import net.minecraft.entity.player.EntityPlayer;
import net.minecraft.world.World;

public class LightvalueHandler extends ITempComponent
{
    @Override
	public float changeTemperature(EntityPlayer player, World world) {
    	return 1.0F / (15.0F / world.getLightBrightness((int)player.posX, (int)player.posY - 1, (int)player.posZ));
	}
}`

`if(!Arcticraft.arcticraftInstance.initialized)`
		`{	`
			`Arcticraft.arcticraftInstance.lightvalueHandler = new LightvalueHandler();`
			`Arcticraft.arcticraftInstance.tempHandler = new TemperatureHandler();			`
			`Arcticraft.arcticraftInstance.tempHandler.addComponent(Arcticraft.arcticraftInstance.chunkProvider);`
			`Arcticraft.arcticraftInstance.tempHandler.addComponent(Arcticraft.arcticraftInstance.lightvalueHandler);`
			
			`Arcticraft.arcticraftInstance.initialized = true;`
		`}`