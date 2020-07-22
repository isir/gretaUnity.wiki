You can add metadata to Unity objects, whose can be sent to and interpreted by Greta, with the script "**Greta Object Metadata**" (GretaObjectMetadata.cs).

We use a such metadata, called "*objectToGazeAt*", in order to indicate a more precise object to look at when we want to gaze at an object (for example to look at the door of a house if we want to gaze at a house).

In this illustration we indicate to gaze at the object called "TrackedSphere" when we want to gaze at the object "TrackedCube". So to do this indirection we fill the metadata "*objectToGazeAt*" of the object "TrackedCube" with the object "TrackedSphere".

<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88175942-da35bd80-cc26-11ea-9294-70be0f3feb45.PNG">
</p>

When the object "TrackedCube" is synchronized with Greta, the object "TrackedSphere" is automatically added to the list of synchronized objects managed by the script "**Greta Environment Synchronizer**" (GretaEnvironmentSynchronizer.cs), and the metadata is sent to Greta.

Greta will interpret the metadata by adding a special object into its Environment:

<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88176954-5a105780-cc28-11ea-91d8-c4f932109a48.PNG">
</p>

In this case, this metadata ("*objectToGazeAt*") will be used y the gaze behavior of Greta in order to gaze at the object "TrackedSphere" when we try to gaze at the object "TrackedCube" (here it is just an illustration of the concept).