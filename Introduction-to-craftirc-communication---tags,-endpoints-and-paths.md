![CraftIRC v3 diagram](http://www.minecraft.myshelter.net/stuff/craftirc3_diagram.png)

If you think this looks confusing, calm down, take a deep breath. Count to 10.

CraftIRC v3 has an engine that can relay messages from one source participant to one or more target participants. This engine sees every participant as a similar entity, without giving anyone special treatment. Participants are called **Endpoints** and can be provided by either CraftIRC itself or any compatible plugin.

Every Endpoint, when it starts running, is registered into CraftIRC in order to become available to send and receive messages. For this to happen, it has to provide a **tag** - a textual name that represents it in the CraftIRC config file.

This name is provided by the participant itself, so if you are adding an external plugin either the plugin has a built-in tag or tags (check that plugin's documentation) or they have to be configured in this plugin's configuration file. However, be careful - There can't be repeated tags; Attempting to add a second endpoint with the same tag will fail and the endpoint will not be available in your server until you change the tag and restart.