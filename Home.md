Welcome to the node-red-contrib-amazon-echo wiki!

This fork contains the following experimental changes:

1. Introduction of Friendly Names for Echo Devices, instead of UUID-generated names. This makes it easier to integrate with external controllers, such as zigbee2mqtt

2. Changed contexts from local to flows, to allow state updates with no wires.

3. Changed output payload definition. Payload now is passing through Amazon Echo payload (obtained from req.body). This allows to identify the intended action associated with the voice command. So if the voice command is "Alexa increase brightness of Kitchen lamp", the payload will contain {'bri':value}.

4. Allows for change of state only (when config.enableinput is set) or direct command, depending on the topic. For example, if the topic is Brightess a command will be sent to the device identified by nodeid with the payload containing {'bri':value}. 

