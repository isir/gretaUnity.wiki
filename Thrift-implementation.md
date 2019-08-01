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

A simple new method would look like this : 
```csharp
public void SendMyVeryImportantMessage(GameObject gameObject)
{
	if (isConnected())
	{
		Message message = new Message
		{
			Type = "myNewMessageType",
			Time = 0,
			Id = "myMessageId",
			Properties = new Dictionary<string, string>
			{
				{"importantNumber", "42"},
				{"importantString", gameObject.name},
				{"otherImportantString", "potato"}
			}
		};
		Thread workThread = new Thread(() => { send(message); });
		workThread.Start();
	}
	else
	{
		Debug.Log("commandReceiver on host: " + getHost() + " and port: " + getPort() + " not connected");
	}
}
```

You can do anything you want in this method, you just need to remember some things : 
- chose an appropriate name for your method
- chose as little arguments as possible so that it can be reused easily afterwards
- always check if Thrift is connected
- if Thrift is connected, make all needed processing and then create the message to send to Greta
- your message type is the first thing Greta will look at and it is how Greta will decide how to treat your message
- all the information you need to give to Greta will be in the message's Properties dictionary, in a string format, so if you need to pass numbers you will have to parse them as such afterwards

Once you have created your new method, you can call it from anywhere you want. There is a reference to the Command Sender in the CharacterAnimation_Single_Autodesk script which handles all of Greta's animation, so either call your message from this script or get the Command Sender's reference from this script. You should never create your own Command Sender, always get the one from CharacterAnimation_Single_Autodesk.

And that is all for the Unity side of the new command. Then you need to go to Greta, in the Thrift module, in the CommandReceiver class and add some new code.

```java
public void perform (Message message) {
	switch (message.getType()) {
		case "animID" :
			handleAnimIdMessage(message);
			break;
		case "object":
			handleObjectMessage(message);
			break;
		case "myNewMessageType":
			handleMyNewMessageTypeMessage(message);
			break;
		default:
			System.err.println("Error : message type not recognized in CommandReceiver. Message id : " + message.getId());
	}
}

private void handleMyNewMessageTypeMessage (Message message) {
	// Do anything you want
}
```

In the perform method, add your new message type to the switch. Create a new method to handle your message and process it however you want !