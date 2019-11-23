# Here are lists of configuration with an explanation on their usage.

### Config:

* **RelayMyChat** (Type: Bool) - This config will relay your chat from roblox and only your chat.
* **RelayAllRobloxChat** (Type: Bool) - This relay everyone's roblox chat (even strangers on roblox) except your if you disable RelayMyChat.
* **RelayAllMixerChat** (Type: Bool) - This relay's everyone's chat from mixer regardless who you are.
* **ChannelName** (Type: String) - The channel name that the bot should be on.
* **Token** (Type: String) - Use this ONLY if your able to get a Implicit Token from a client (such as Mixer developer site) otherwise leave empty and the internal software will give future authorization instruction.


### Example Configuration:
```
{
"RelayMyChat":true,
"RelayAllRobloxChat":false,
"RelayAllMixerChat":true,
"ChannelName":"",
"Token":""
}
```
