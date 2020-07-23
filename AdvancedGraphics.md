Allows Weapons to utilize multiple possible graphics, can either be controlled by item quality or be totally random

```xml
		<graphicData>
			<texPath>Things/Item/Equipment/WeaponMelee/Ork/KrudeChoppa</texPath>
			<graphicClass>AdvancedGraphics.Graphic_AdvancedSingle</graphicClass>
			<shaderType>CutoutComplex</shaderType>
		</graphicData>
		<comps>    
			<li Class="AdvancedGraphics.CompProperties_AdvancedGraphic">
				<randomised>true</randomised>
			</li> 
		</comps>
```
this example would choose randomly from the items in the image below, take note of the file path used
![example folder](https://i.gyazo.com/28da0a05226247e53406a8748fbb78ee.png)