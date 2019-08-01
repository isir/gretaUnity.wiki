Unity and Greta communicate through Thrift. Thrift is a framework that allows multiple apps coded in different languages to communicate through messages.

# FAP, BAP and Sound

Whenever the Greta agent linked to Unity moves its face, body or talks, the movement and sounds are replicated by Unity. This treatment happens automatically. How does that work ?

On the Greta side, you have a configuration loaded. In this configuration you will need 4 modules : 
- Thrift.CommandReceiver, to receive the messages sent by Unity
- Thrift.AudioSender, to update Unity on any new sound activity
- Thrift.FAPSender, to update Unity on any new FAP (face animation)
- Thrift.BAPSender, to update Unity on any new BAP (body animation)

So every time there is something that needs to be notified to Unity, one of these modules is going to send a message via Thrift that will be automatically processed in Unity.

![Example configuration for Greta](https://github.com/isir/gretaUnity/blob/master/wiki_images/configThrift.png)

You can see an example of how these modules are linked in this Greta configuration.

# Command Sender and how to create new messages and interactions

FAP, BAP and sound are automatically updated, but what about everything else ? This happens in the CommandSender script. If you want to create a new functionality and send a brand new message to Greta via Unity, you will need to create a new method in the CommandSender script.

