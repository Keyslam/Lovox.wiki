A model needs ModelData to be able to render anything.
Here's how you load or create your models.

***

Creates and returns a new model from the path specified.

`ModelData.newFromPath(path)`

***

Creates and returns a new (2d) model from the ImageData provided.

`ModelData.newFromImage(ImageData)` 

***

Creates and returns a new (2d) model from the graphical functions in the function.

`ModelData.newFromFunc(func, width, height)` 

***

Creates and returns a new model. Automatically detects if source is a path, imagedata, etc.

`ModelData.new(source)` 

***

Shortcut for ModelData.new().

`ModelData(Source)` 