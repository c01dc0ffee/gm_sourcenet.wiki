
# INetMessage

```lua
number GetType()  -- Returns the type number of the net message
number GetGroup()  -- Returns the group number of the net message
string GetName()  -- Returns the name of the net message (e.g. net_Tick)
CNetChan GetNetChannel()  -- Returns the net channel associated with the net message
void SetNetChannel(CNetChan chan)  -- Overrides the net channel associated with the net message
bool IsReliable()  -- Returns if the message type is sent reliably
void SetReliable(bool value)  -- Sets if the net message should be sent reliably
bool ReadFromBuffer(bf_read buf)  -- Decodes the net message from a byte buffer
bool WriteToBuffer(bf_write buf)  -- Encodes the net message into a byte buffer
bool Process()  -- Requests the engine to take action on the net message
```
