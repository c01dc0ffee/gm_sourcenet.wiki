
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
__eq	=	function: 0x405ea198
__gc	=	function: 0x405ea1d0
__index	=	function: 0x405ea1f0
__newindex	=	function: 0x405ea210
__tostring	=	function: 0x405ea258
MetaID	=	56
MetaName	=	INetMessage
```

# CNetChan

```lua
CanPacket	=	function: 0x405e4a48
Clear	=	function: 0x405e4af0
DenyFile	=	function: 0x405e49c8
DumpNetMessages	=	function: 0x405e4840
GetAddress	=	function: 0x405e51b8
GetAvgChoke	=	function: 0x405e4d40
GetAvgData	=	function: 0x405e4d80
GetAvgLatency	=	function: 0x405e4cb8
GetAvgLoss	=	function: 0x405e4d00
GetAvgPackets	=	function: 0x405e4dc0
GetBackgroundMode	=	function: 0x405e5390
GetBufferSize	=	function: 0x405e55d0
GetChallengeNr	=	function: 0x405e5680
GetCommandInterpolationAmount	=	function: 0x405e5920
GetCompressionMode	=	function: 0x405e5420
GetConnectTime	=	function: 0x405e5d20
GetDataRate	=	function: 0x405e5550
GetDropNumber	=	function: 0x405e5638
GetIncomingFragments	=	function: 0x405e4ff8
GetLastReceivedTime	=	function: 0x405e5240
GetLatency	=	function: 0x405e4c78
GetMaxRoutablePayloadSize	=	function: 0x405e54b0
GetName	=	function: 0x405e52d0
GetNetChannelHandler	=	function: 0x405e5168
GetNetMessage	=	function: 0x405e48d0
GetNetMessageNum	=	function: 0x405e4888
GetNumBitsWritten	=	function: 0x405e5618
GetOutgoingQueueFragments	=	function: 0x405e4f58
GetOutgoingQueueSize	=	function: 0x405e4aa8
GetPacketBytes	=	function: 0x405e5890
GetPacketResponseLatency	=	function: 0x405e5978
GetPacketTime	=	function: 0x405e5848
GetRate	=	function: 0x405e5310
GetReliableBuffer	=	function: 0x405e5090
GetRemoteAddress	=	function: 0x405e4bf0
GetRemoteFramerate	=	function: 0x405e59c8
GetSequenceData	=	function: 0x405e5710
GetSequenceNr	=	function: 0x405e4e50
GetStreamProgress	=	function: 0x405e58d8
GetSubChannels	=	function: 0x405e5048
GetTable	=	function: 0x405e4058
GetTime	=	function: 0x405e4c38
GetTimeConnected	=	function: 0x405e5cd8
GetTimeSinceLastReceived	=	function: 0x405e4e98
GetTimeout	=	function: 0x405e5c58
GetTimeoutSeconds	=	function: 0x405e5bf0
GetTotalData	=	function: 0x405e4e08
GetUnreliableBuffer	=	function: 0x405e50d8
GetVoiceBuffer	=	function: 0x405e5120
HasPendingReliableData	=	function: 0x405e4a88
IsLoopback	=	function: 0x405e5af0
IsNull	=	function: 0x405e4908
IsOverflowed	=	function: 0x405e5bd0
IsPlayback	=	function: 0x405e5b90
IsTimedOut	=	function: 0x405e5b50
IsTimingOut	=	function: 0x405e5b30
IsValid	=	function: 0x405e4078
IsValidPacket	=	function: 0x405e5800
MetaID	=	46
MetaName	=	CNetChan
QueueOutgoingFragments	=	function: 0x405e4fa8
RequestFile	=	function: 0x405e4a08
Reset	=	function: 0x405e4ad0
ResetStreaming	=	function: 0x405e6a30
SendData	=	function: 0x405e4948
SendFile	=	function: 0x405e4988
SendNetMsg	=	function: 0x405e4bb0
SetBackgroundMode	=	function: 0x405e53d8
SetChallengeNr	=	function: 0x405e56c8
SetChoked	=	function: 0x405e57a0
SetCompressionMode	=	function: 0x405e5468
SetConnectTime	=	function: 0x405e51f8
SetDataRate	=	function: 0x405e5590
SetFileTransmissionMode	=	function: 0x405e57e0
SetInterpolationAmount	=	function: 0x405e5a10
SetLastReceivedTime	=	function: 0x405e5288
SetMaxBufferSize	=	function: 0x405e5aa8
SetMaxRoutablePayloadSize	=	function: 0x405e5500
SetName	=	function: 0x405e52f0
SetRate	=	function: 0x405e5350
SetRemoteFramerate	=	function: 0x405e5a60
SetSequenceData	=	function: 0x405e5758
SetTimeout	=	function: 0x405e5c98
SetTimeoutSeconds	=	function: 0x405e5c10
Shutdown	=	function: 0x405e4b30
StartStreaming	=	function: 0x405e69e8
Transmit	=	function: 0x405e4b70
UpdateMessageStats	=	function: 0x405e69a0
__eq	=	function: 0x405e4018
__index	=	function: 0x405e4820
__newindex	=	function: 0x405e4038
__tostring	=	function: 0x405e3fe0
```

# INetChannelHandler

```lua
GetTable	=	function: 0x405e88a8
MetaID	=	52
MetaName	=	INetChannelHandler
__eq	=	function: 0x405e8868
__index	=	function: 0x405e8cf0
__newindex	=	function: 0x405e8888
__tostring	=	function: 0x405e8830
```

# INetworkStringTableContainer

```lua
FindTable	=	function: 0x2466c228
GetNumTables	=	function: 0x2466c0f0
GetTable	=	function: 0x2466c138
MetaID	=	53
MetaName	=	INetworkStringTableContainer
__eq	=	function: 0x2466c090
__index	=	function: 0x2466c118
__newindex	=	function: 0x2466c0b0
__tostring	=	function: 0x2466c058
```

# netadr_t

```lua
GetIP	=	function: 0x2466bb60
GetPort	=	function: 0x2466bba0
GetSteamID	=	function: 0x2466bbe0
GetTable	=	function: 0x2466b8d0
GetType	=	function: 0x2466bc20
IsLocalhost	=	function: 0x2466b910
IsLoopback	=	function: 0x2466b950
IsReservedAdr	=	function: 0x2466b970
IsValid	=	function: 0x2466b9b8
MetaID	=	51
MetaName	=	netadr_t
ToString	=	function: 0x2466b8b0
__eq	=	function: 0x2466b850
__gc	=	function: 0x2466b688
__index	=	function: 0x2466b870
__newindex	=	function: 0x2466b890
__tostring	=	function: 0x2466b8f0
```