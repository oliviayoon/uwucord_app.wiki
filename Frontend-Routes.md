# Frontend Routes
Components will be defined as follows:
* ```Root```
  * ```App```
     * Main Component

The following routes defined in App will render the main component along with any nested components:
* ```/```
   * ```Splash```
* ```/login```
   * ```SessionForm``` (login form)
* ```/register```
   * ```SessionForm``` (signup form)
* ```/channels/@me```
   * ```ServerMembershipsIndex```
   * ```DirectMessagesIndex```
* ```/channels/:serverId/:channelId```
   * ```ServersIndex```
   * ```ChannelsIndex```
      * ```ChannelMessages```
   * ```ServerMembersIndex```