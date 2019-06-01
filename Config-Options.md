**All of the WebSocketServer configs require a full server restart for any changes to take effect!**
### Config
Config Option | Value Type | Default Value | Description
-- | :--: | :--: | --
**`srvnamevars_WebSocketServer_Enabled`** | Boolean | false | Enables the websocket server for live updates of the server name on your website.  **Requires the dependency `websocket-sharp.dll` be placed in the dependencies folder.**
**`srvnamevars_WebSocketServer_Port`** | Integer | 8081 | What port do you want the websocket to run on? Must be a valid port that is high enough that your OS does not require admin/root privileges to use.
**`srvnamevars_WebSocketServer_ServiceName`** | String | scpsl | The name you will need to enter to connect after the / that follows the websocket address. **It is advised to set this to a random value (with no spaces) for security reasons.**