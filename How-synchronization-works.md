Synchronization between Greta and Unity player
==============================================

In order to synchronize objects and external characters with Greta, there is a script to add into the Unity scene: **Greta Environment Synchronizer** (GretaEnvironmentSynchronizer.cs).

<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88153040-2ec84100-cc05-11ea-923d-43d4dceba101.PNG">
</p>

This script allows us to indicate which objects will be synchronized from Unity to Greta. It is in charge to send objects position, rotations and scale. It contains an array of objects and a parameter to indicate which Character Animation Script will be used to communicate these informations. Indeed, in the manner of "**Animation Command Sender Tester**", "**Greta Character Synchronizer**" and "**Greta Object Tracker**", this script use "**Greta Character Animator**" to send and receive data to/from Greta.

At each frame, "**Greta Environment Synchronizer**" will check for each object in the list of synchronized objects if the object has changed its position, rotation or scale. It is very easy to check this with the "*hasChanged*" boolean in the Transform of the object. Transform is a script attached to all Unity objects in a scene, and managing the position, rotation and scale of the object. The "*hasChanged*" boolean is set to true as soon as a change occurs in the Transform. By overriding it, and checking when it changes to true, we can detect every change in the Transform. For each synchronized objects whose Transform has changed, the "**Greta Environment Synchronizer**" script directly asks the "**Thrift Command Sender**" of "**Greta Character Animator**" to send a message to Greta by passing the related object to it.

In the "**Thrift Command Sender**", we retrieve the coordinates from the Transform of the object in order to communicate them to Greta. However, the coordinates cannot be sent as such, because the coordinate system is not the same in Greta and Unity, and the objects do not have the same pivot. The Unity x-axis is inverted in Greta, so the x-coordinate must be inverted, but also the rotations in y and z must be inverted. The most delicate thing is to change the location of the pivot. The pivot of an object in Unity is in its center, while the pivot of a Greta object is in the bottom right of the object.

**Coordinate system in Greta:**
<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88153045-2f60d780-cc05-11ea-884a-3b8f187391db.png">
</p>

**Coordinate system in Unity:**
<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88153046-2f60d780-cc05-11ea-89db-ffffdea83862.png">
</p>

This means that when an object rotates or changes its scale, its coordinates in Unity and Greta no longer match, even after reversing the x-axis. To fix this, we had to create a "shift" vector to add to the object's coordinates in order to adjust it according to the Greta pivot.

<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88153047-2ff96e00-cc05-11ea-8f5c-7999a7be14cb.png">
</p>

Once the coordinates have been adapted for Greta, we create a message with the type "*object*". The content of this message is more complex than the animation file playback feature of the "**Animation Command Sender Tester**" script. We fill the property dictionary of the message with keys/values, both strings. We put the position in x, y and z, the rotation quaternion in x, y, z and w, the scale of the object in x, y and z, as well as the unique identifier of the object in order to be able to recognize it later. Once the message is created, it is sent through the Thrift channel (port 9912 for messages).

On the Greta side, the "**Thrift Command Receiver**" module receives this message. Seeing that it has an "*object*" type, and the *handleObjectMessage()* method is called. From the data in the received message, we create the received object, or if it already exists in the environment of Greta, update it.

<p align="center">
	<img alt="drawing" src="https://user-images.githubusercontent.com/54807091/88170780-8921cb80-cc1e-11ea-8642-833ac05cbe18.PNG">
</p>

In order to better differentiate native Greta objects and the objects coming from GretaUnity, we add a "*UnityObjects*" node parent of all these GretaUnity objects. When a message is received, we first check if this node exists, otherwise we create it. Then, we check if the object is already in the Greta environment from its unique id sent by Unity. If it exists, we update its coordinates details based on those in the message properties. If it doesn't exist, we create it. So the new object are visible in the Greta environment and in the native Ogre player of Greta.

<p align="center">
	<img alt="drawing" width="505" src="https://user-images.githubusercontent.com/54807091/88153041-2ec84100-cc05-11ea-8414-2ce7bcbd0213.PNG">
</p>

<p align="center">
	<img alt="drawing" width="650" src="https://user-images.githubusercontent.com/54807091/88153043-2f60d780-cc05-11ea-93e5-cc428a41ae99.PNG">
</p>