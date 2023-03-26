

# Global

## AngleDiff()

### Returns the number of degrees difference between two yaw angles

### Return type: float

| name | type |
| --- | --- |
| float_1 | float |
| float_2 | float |
### Example : `function AngleDiff( float_1, float_2 ) end`
## AnglesToVector()

### Generate a vector given a QAngles

### Return type: Vector

| name | type |
| --- | --- |
| QAngle_1 | QAngle |
### Example : `function AnglesToVector( QAngle_1 ) end`
## AppendToLogFile()

### AppendToLogFile is deprecated. Print to the console for logging instead.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function AppendToLogFile( string_1, string_2 ) end`
## AxisAngleToQuaternion()

### (vector,float) constructs a quaternion representing a rotation by angle around the specified vector axis

### Return type: Quaternion

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
### Example : `function AxisAngleToQuaternion( Vector_1, float_2 ) end`
## CalcClosestPointOnEntityOBB()

### Compute the closest point on the OBB of an entity.

### Return type: Vector

| name | type |
| --- | --- |
| handle_1 | handle |
| Vector_2 | Vector |
### Example : `function CalcClosestPointOnEntityOBB( handle_1, Vector_2 ) end`
## CalcDistanceBetweenEntityOBB()

### Compute the distance between two entity OBB. A negative return value indicates an input error. A return value of zero indicates that the OBBs are overlapping.

### Return type: float

| name | type |
| --- | --- |
| handle_1 | handle |
| handle_2 | handle |
### Example : `function CalcDistanceBetweenEntityOBB( handle_1, handle_2 ) end`
## CalcDistanceToLineSegment2D()

### 

### Return type: float

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
### Example : `function CalcDistanceToLineSegment2D( Vector_1, Vector_2, Vector_3 ) end`
## CancelEntityIOEvents()

### Create all I/O events for a particular entity

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
### Example : `function CancelEntityIOEvents( ehandle_1 ) end`
## CreateDamageInfo()

### (hInflictor, hAttacker, flDamage) - Allocate a damageinfo object, used as an argument to TakeDamage(). Call DestroyDamageInfo( hInfo ) to free the object.

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| handle_2 | handle |
| Vector_3 | Vector |
| Vector_4 | Vector |
| float_5 | float |
| int_6 | int |
### Example : `function CreateDamageInfo( handle_1, handle_2, Vector_3, Vector_4, float_5, int_6 ) end`
## CreateEffect()

### Pass table - Inputs: entity, effect

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function CreateEffect( handle_1 ) end`
## CreateSceneEntity()

### Create a scene entity to play the specified scene.

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CreateSceneEntity( string_1 ) end`
## CreateTrigger()

### CreateTrigger( vecMin, vecMax ) : Creates and returns an AABB trigger

### Return type: handle

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
### Example : `function CreateTrigger( Vector_1, Vector_2, Vector_3 ) end`
## CreateTriggerRadiusApproximate()

### CreateTriggerRadiusApproximate( vecOrigin, flRadius ) : Creates and returns an AABB trigger thats bigger than the radius provided

### Return type: handle

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
### Example : `function CreateTriggerRadiusApproximate( Vector_1, float_2 ) end`
## CreateUniformRandomStream()

### ( iSeed ) - Creates a separate random number stream.

### Return type: handle

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CreateUniformRandomStream( int_1 ) end`
## CrossVectors()

### (vector,vector) cross product between two vectors

### Return type: Vector

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
### Example : `function CrossVectors( Vector_1, Vector_2 ) end`
## DebugBreak()

### Breaks in the debugger

### Return type: void

### Example : `function DebugBreak(  ) end`
## DebugDrawBox()

### Draw a debug overlay box (origin, mins, maxs, forward, r, g, b, a, duration )

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| float_8 | float |
### Example : `function DebugDrawBox( Vector_1, Vector_2, Vector_3, int_4, int_5, int_6, int_7, float_8 ) end`
## DebugDrawBoxDirection()

### Draw a debug forward box (cent, min, max, forward, vRgb, a, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
| Vector_4 | Vector |
| Vector_5 | Vector |
| float_6 | float |
| float_7 | float |
### Example : `function DebugDrawBoxDirection( Vector_1, Vector_2, Vector_3, Vector_4, Vector_5, float_6, float_7 ) end`
## DebugDrawCircle()

### Draw a debug circle (center, vRgb, a, rad, ztest, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| float_4 | float |
| bool_5 | bool |
| float_6 | float |
### Example : `function DebugDrawCircle( Vector_1, Vector_2, float_3, float_4, bool_5, float_6 ) end`
## DebugDrawClear()

### Try to clear all the debug overlay info

### Return type: void

### Example : `function DebugDrawClear(  ) end`
## DebugDrawLine()

### Draw a debug overlay line (origin, target, r, g, b, ztest, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| bool_6 | bool |
| float_7 | float |
### Example : `function DebugDrawLine( Vector_1, Vector_2, int_3, int_4, int_5, bool_6, float_7 ) end`
## DebugDrawLine_vCol()

### Draw a debug line using color vec (start, end, vRgb, a, ztest, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
| bool_4 | bool |
| float_5 | float |
### Example : `function DebugDrawLine_vCol( Vector_1, Vector_2, Vector_3, bool_4, float_5 ) end`
## DebugDrawScreenTextLine()

### Draw text with a line offset (x, y, lineOffset, text, r, g, b, a, duration)

### Return type: void

| name | type |
| --- | --- |
| float_1 | float |
| float_2 | float |
| int_3 | int |
| string_4 | string |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| float_9 | float |
### Example : `function DebugDrawScreenTextLine( float_1, float_2, int_3, string_4, int_5, int_6, int_7, int_8, float_9 ) end`
## DebugDrawSphere()

### Draw a debug sphere (center, vRgb, a, rad, ztest, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| float_4 | float |
| bool_5 | bool |
| float_6 | float |
### Example : `function DebugDrawSphere( Vector_1, Vector_2, float_3, float_4, bool_5, float_6 ) end`
## DebugDrawText()

### Draw text in 3d (origin, text, bViewCheck, duration)

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| string_2 | string |
| bool_3 | bool |
| float_4 | float |
### Example : `function DebugDrawText( Vector_1, string_2, bool_3, float_4 ) end`
## DebugScreenTextPretty()

### Draw pretty debug text (x, y, lineOffset, text, r, g, b, a, duration, font, size, bBold)

### Return type: void

| name | type |
| --- | --- |
| float_1 | float |
| float_2 | float |
| int_3 | int |
| string_4 | string |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| float_9 | float |
| string_10 | string |
| int_11 | int |
| bool_12 | bool |
### Example : `function DebugScreenTextPretty( float_1, float_2, int_3, string_4, int_5, int_6, int_7, int_8, float_9, string_10, int_11, bool_12 ) end`
## DestroyDamageInfo()

### Free a damageinfo object that was created with CreateDamageInfo().

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function DestroyDamageInfo( handle_1 ) end`
## DoEntFire()

### #EntFire:Generate and entity i/o event

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| string_3 | string |
| float_4 | float |
| handle_5 | handle |
| handle_6 | handle |
### Example : `function DoEntFire( string_1, string_2, string_3, float_4, handle_5, handle_6 ) end`
## DoEntFireByInstanceHandle()

### #EntFireByHandle:Generate and entity i/o event

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| string_3 | string |
| float_4 | float |
| handle_5 | handle |
| handle_6 | handle |
### Example : `function DoEntFireByInstanceHandle( handle_1, string_2, string_3, float_4, handle_5, handle_6 ) end`
## DoIncludeScript()

### Execute a script (internal)

### Return type: bool

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function DoIncludeScript( string_1, handle_2 ) end`
## DoScriptAssert()

### #ScriptAssert:Asserts the passed in value. Prints out a message and brings up the assert dialog.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
| string_2 | string |
### Example : `function DoScriptAssert( bool_1, string_2 ) end`
## DoUniqueString()

### #UniqueString:Generate a string guaranteed to be unique across the life of the script VM, with an optional root string. Useful for adding data to tables when not sure what keys are already in use in that table.

### Return type: string

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function DoUniqueString( string_1 ) end`
## EmitSoundOn()

### Play named sound on Entity

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function EmitSoundOn( string_1, handle_2 ) end`
## EmitSoundOnClient()

### Play named sound only on the client for the passed in player

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function EmitSoundOnClient( string_1, handle_2 ) end`
## EntIndexToHScript()

### Turn an entity index integer to an HScript representing that entity's script instance.

### Return type: handle

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function EntIndexToHScript( int_1 ) end`
## ExponentialDecay()

### Smooth curve decreasing slower as it approaches zero

### Return type: float

| name | type |
| --- | --- |
| float_1 | float |
| float_2 | float |
| float_3 | float |
### Example : `function ExponentialDecay( float_1, float_2, float_3 ) end`
## FireEntityIOInputNameOnly()

### Fire Entity's Action Input w/no data

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| string_2 | string |
### Example : `function FireEntityIOInputNameOnly( ehandle_1, string_2 ) end`
## FireEntityIOInputString()

### Fire Entity's Action Input with passed String - you own the memory

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| string_2 | string |
| string_3 | string |
### Example : `function FireEntityIOInputString( ehandle_1, string_2, string_3 ) end`
## FireEntityIOInputVec()

### Fire Entity's Action Input with passed Vector - you own the memory

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| string_2 | string |
| Vector_3 | Vector |
### Example : `function FireEntityIOInputVec( ehandle_1, string_2, Vector_3 ) end`
## FireGameEvent()

### Fire a game event.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function FireGameEvent( string_1, handle_2 ) end`
## FireGameEventLocal()

### Fire a game event without broadcasting to the client.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function FireGameEventLocal( string_1, handle_2 ) end`
## FrameTime()

### Get the time spent on the server in the last frame

### Return type: float

### Example : `function FrameTime(  ) end`
## GetActiveSpawnGroupHandle()

### Returns the currently active spawn group handle

### Return type: int

### Example : `function GetActiveSpawnGroupHandle(  ) end`
## GetFrameCount()

### Returns the engines current frame count

### Return type: int

### Example : `function GetFrameCount(  ) end`
## GetListenServerHost()

### Get the local player on a listen server.

### Return type: handle

### Example : `function GetListenServerHost(  ) end`
## GetMapName()

### Get the name of the map.

### Return type: string

### Example : `function GetMapName(  ) end`
## GetMaxOutputDelay()

### Get the longest delay for all events attached to an output

### Return type: float

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| string_2 | string |
### Example : `function GetMaxOutputDelay( ehandle_1, string_2 ) end`
## GetPhysAngularVelocity()

### Get Angular Velocity for VPHYS or normal object. Returns a vector of the axis of rotation, multiplied by the degrees of rotation per second.

### Return type: Vector

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function GetPhysAngularVelocity( handle_1 ) end`
## GetPhysVelocity()

### Get Velocity for VPHYS or normal object

### Return type: Vector

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function GetPhysVelocity( handle_1 ) end`
## InitLogFile()

### InitLogFile is deprecated. Print to the console for logging instead.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function InitLogFile( string_1, string_2 ) end`
## IsClient()

### Returns true if this is lua running from the client.dll.

### Return type: bool

### Example : `function IsClient(  ) end`
## IsDedicatedServer()

### Returns true if this server is a dedicated server.

### Return type: bool

### Example : `function IsDedicatedServer(  ) end`
## IsInToolsMode()

### Returns true if this is lua running within tools mode.

### Return type: bool

### Example : `function IsInToolsMode(  ) end`
## IsMarkedForDeletion()

### Returns true if the entity is valid and marked for deletion.

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function IsMarkedForDeletion( handle_1 ) end`
## IsServer()

### Returns true if this is lua running from the server.dll.

### Return type: bool

### Example : `function IsServer(  ) end`
## IsValidEntity()

### Checks to see if the given hScript is a valid entity

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function IsValidEntity( handle_1 ) end`
## LerpVectors()

### (vector,vector,float) lerp between two vectors by a float factor returning new vector

### Return type: Vector

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function LerpVectors( Vector_1, Vector_2, float_3 ) end`
## ListenToGameEvent()

### Register as a listener for a game event from script.

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
| handle_3 | handle |
### Example : `function ListenToGameEvent( string_1, handle_2, handle_3 ) end`
## LoadKeyValues()

### Creates a table from the specified keyvalues text file

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function LoadKeyValues( string_1 ) end`
## LoadKeyValuesFromString()

### Creates a table from the specified keyvalues string

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function LoadKeyValuesFromString( string_1 ) end`
## LocalTime()

### Get the current local time

### Return type: table

### Example : `function LocalTime(  ) end`
## MakeStringToken()

### Checks to see if the given hScript is a valid entity

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function MakeStringToken( string_1 ) end`
## ManuallyTriggerSpawnGroupCompletion()

### Triggers the creation of entities in a manually-completed spawn group

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ManuallyTriggerSpawnGroupCompletion( int_1 ) end`
## Msg()

### Print a message

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Msg( string_1 ) end`
## Plat_FloatTime()

### Get the current float time from the engine

### Return type: float

### Example : `function Plat_FloatTime(  ) end`
## PlayerInstanceFromIndex()

### Get a script instance of a player by index.

### Return type: handle

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function PlayerInstanceFromIndex( int_1 ) end`
## PrecacheEntityFromTable()

### Precache an entity from KeyValues in table

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
| handle_3 | handle |
### Example : `function PrecacheEntityFromTable( string_1, handle_2, handle_3 ) end`
## PrecacheEntityListFromTable()

### Precache a list of entity KeyValues tables

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| handle_2 | handle |
### Example : `function PrecacheEntityListFromTable( handle_1, handle_2 ) end`
## PrecacheResource()

### ( modelName, context ) - Manually precache a single model

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function PrecacheResource( string_1, handle_2 ) end`
## PrintLinkedConsoleMessage()

### Print a console message with a linked console command

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function PrintLinkedConsoleMessage( string_1, string_2 ) end`
## QSlerp()

### (from angle, to angle, time) - Spherical lerp of angle from->to based on time

### Return type: QAngle

| name | type |
| --- | --- |
| QAngle_1 | QAngle |
| QAngle_2 | QAngle |
| float_3 | float |
### Example : `function QSlerp( QAngle_1, QAngle_2, float_3 ) end`
## RandomFloat()

### Get a random float within a range

### Return type: float

| name | type |
| --- | --- |
| float_1 | float |
| float_2 | float |
### Example : `function RandomFloat( float_1, float_2 ) end`
## RandomInt()

### Get a random int within a range

### Return type: int

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
### Example : `function RandomInt( int_1, int_2 ) end`
## RegisterSpawnGroupFilterProxy()

### Create a C proxy for a script-based spawn group filter

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function RegisterSpawnGroupFilterProxy( string_1 ) end`
## ReloadMOTD()

### Reloads the MotD file

### Return type: void

### Example : `function ReloadMOTD(  ) end`
## RemoveSpawnGroupFilterProxy()

### Remove the C proxy for a script-based spawn group filter

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function RemoveSpawnGroupFilterProxy( string_1 ) end`
## RotateOrientation()

### Rotate a QAngle by another QAngle.

### Return type: QAngle

| name | type |
| --- | --- |
| QAngle_1 | QAngle |
| QAngle_2 | QAngle |
### Example : `function RotateOrientation( QAngle_1, QAngle_2 ) end`
## RotatePosition()

### Rotate a Vector around a point.

### Return type: Vector

| name | type |
| --- | --- |
| Vector_1 | Vector |
| QAngle_2 | QAngle |
| Vector_3 | Vector |
### Example : `function RotatePosition( Vector_1, QAngle_2, Vector_3 ) end`
## RotateQuaternionByAxisAngle()

### (quaternion,vector,float) rotates a quaternion by the specified angle around the specified vector axis

### Return type: Quaternion

| name | type |
| --- | --- |
| Quaternion_1 | Quaternion |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function RotateQuaternionByAxisAngle( Quaternion_1, Vector_2, float_3 ) end`
## RotationDelta()

### Find the delta between two QAngles.

### Return type: QAngle

| name | type |
| --- | --- |
| QAngle_1 | QAngle |
| QAngle_2 | QAngle |
### Example : `function RotationDelta( QAngle_1, QAngle_2 ) end`
## RotationDeltaAsAngularVelocity()

### converts delta QAngle to an angular velocity Vector

### Return type: Vector

| name | type |
| --- | --- |
| QAngle_1 | QAngle |
| QAngle_2 | QAngle |
### Example : `function RotationDeltaAsAngularVelocity( QAngle_1, QAngle_2 ) end`
## Say()

### Have Entity say string, and teamOnly or not

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| bool_3 | bool |
### Example : `function Say( handle_1, string_2, bool_3 ) end`
## ScreenShake()

### Start a screenshake with the following parameters. vecCenter, flAmplitude, flFrequency, flDuration, flRadius, eCommand( SHAKE_START = 0, SHAKE_STOP = 1 ), bAirShake

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| float_3 | float |
| float_4 | float |
| float_5 | float |
| int_6 | int |
| bool_7 | bool |
### Example : `function ScreenShake( Vector_1, float_2, float_3, float_4, float_5, int_6, bool_7 ) end`
## ScriptCoopCollectBonusCoin()

### Marks one of the bonus coins as collected.

### Return type: void

### Example : `function ScriptCoopCollectBonusCoin(  ) end`
## ScriptCoopExtendRoundDurationTime()

### Extends the round time after checkpoint during the mission.

### Return type: void

| name | type |
| --- | --- |
| float_1 | float |
### Example : `function ScriptCoopExtendRoundDurationTime( float_1 ) end`
## ScriptCoopGiveC4sToCTs()

### Will give the number of specified C4s to all alive CT players.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ScriptCoopGiveC4sToCTs( int_1 ) end`
## ScriptCoopMissionGetMissionNumber()

### Gets the mission number for the current map - maps can have multiple missions on them.

### Return type: int

### Example : `function ScriptCoopMissionGetMissionNumber(  ) end`
## ScriptCoopMissionRespawnDeadPlayers()

### Respawns players only.

### Return type: void

### Example : `function ScriptCoopMissionRespawnDeadPlayers(  ) end`
## ScriptCoopMissionSetDeadPlayerRespawnEnabled()

### Controls whether player respawns can happen.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
### Example : `function ScriptCoopMissionSetDeadPlayerRespawnEnabled( bool_1 ) end`
## ScriptCoopMissionSetNextRespawnIn()

### Set the next respawn wave to happen in this many seconds.

### Return type: void

| name | type |
| --- | --- |
| float_1 | float |
| bool_2 | bool |
### Example : `function ScriptCoopMissionSetNextRespawnIn( float_1, bool_2 ) end`
## ScriptCoopMissionSpawnFirstEnemies()

### Spawns the first wave of enemies in coop.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ScriptCoopMissionSpawnFirstEnemies( int_1 ) end`
## ScriptCoopMissionSpawnNextWave()

### Tells the next wave of enemies to spawn in coop.	Also respawns player.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ScriptCoopMissionSpawnNextWave( int_1 ) end`
## ScriptCoopResetRoundStartTime()

### Resets the round time and starts the mission.

### Return type: void

### Example : `function ScriptCoopResetRoundStartTime(  ) end`
## ScriptCoopSetBotQuotaAndRefreshSpawns()

### Sets the bot quota considering the # of players connected and refreshes the spawns.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ScriptCoopSetBotQuotaAndRefreshSpawns( int_1 ) end`
## ScriptCoopToggleEntityOutlineHighlights()

### Highlights all dropped weapons for players, or removes all highlights.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
### Example : `function ScriptCoopToggleEntityOutlineHighlights( bool_1 ) end`
## ScriptGetBestTrainingCourseTime()

### Gets the player's best time for completing the timed course.

### Return type: int

### Example : `function ScriptGetBestTrainingCourseTime(  ) end`
## ScriptGetGameMode()

### Gets the current game mode.

### Return type: int

### Example : `function ScriptGetGameMode(  ) end`
## ScriptGetGameType()

### Gets the current game type.

### Return type: int

### Example : `function ScriptGetGameType(  ) end`
## ScriptGetPlayerCompletedTraining()

### Returns true if the player has completed the initial portion of the training map.

### Return type: bool

### Example : `function ScriptGetPlayerCompletedTraining(  ) end`
## ScriptGetRoundsPlayed()

### Get the number of rounds played so far.

### Return type: int

### Example : `function ScriptGetRoundsPlayed(  ) end`
## ScriptGetValveTrainingCourseTime()

### Gets Valve's best time for completing the timed course.

### Return type: int

### Example : `function ScriptGetValveTrainingCourseTime(  ) end`
## ScriptHighlightAmmoCounter()

### Sends an event that is just used by the instructor system to show a hint highlighting the ammo counter.

### Return type: void

### Example : `function ScriptHighlightAmmoCounter(  ) end`
## ScriptIsLocalPlayerUsingController()

### Returns whether the player is playing with a controller or not.

### Return type: bool

### Example : `function ScriptIsLocalPlayerUsingController(  ) end`
## ScriptIsWarmupPeriod()

### Is it warmup or not.

### Return type: bool

### Example : `function ScriptIsWarmupPeriod(  ) end`
## ScriptLobbyMapVetoFinished()

### Switch to the selected map after lobby map veto finished.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| bool_2 | bool |
| bool_3 | bool |
| string_4 | string |
### Example : `function ScriptLobbyMapVetoFinished( string_1, bool_2, bool_3, string_4 ) end`
## ScriptPrintMessageCenterAll()

### Prints an alert message in the center print method to all players.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function ScriptPrintMessageCenterAll( string_1 ) end`
## ScriptPrintMessageCenterAllWithParams()

### Prints an alert message in the center print method to all players. Needs to pass token/message. param1, param2, param3. Can pass null if you need less than 3.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| string_3 | string |
| string_4 | string |
### Example : `function ScriptPrintMessageCenterAllWithParams( string_1, string_2, string_3, string_4 ) end`
## ScriptPrintMessageCenterTeam()

### Prints an alert message in the center print method to the specified team.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| string_2 | string |
### Example : `function ScriptPrintMessageCenterTeam( int_1, string_2 ) end`
## ScriptPrintMessageChatAll()

### Prints a message in chat to all players.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function ScriptPrintMessageChatAll( string_1 ) end`
## ScriptPrintMessageChatTeam()

### Prints a message in chat to the specified team.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| string_2 | string |
### Example : `function ScriptPrintMessageChatTeam( int_1, string_2 ) end`
## ScriptSetBestTrainingCourseTime()

### Sets the player's best time for completing the timed course.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function ScriptSetBestTrainingCourseTime( int_1 ) end`
## ScriptSetMiniScoreHidden()

### Toggles the visibility of the miniscoreboard hud element.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
### Example : `function ScriptSetMiniScoreHidden( bool_1 ) end`
## ScriptSetPlayerCompletedTraining()

### Sets whether the player has completed the initial portion of the training map.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
### Example : `function ScriptSetPlayerCompletedTraining( bool_1 ) end`
## ScriptSetRadarHidden()

### Toggles the visibility of the radar hud element.

### Return type: void

| name | type |
| --- | --- |
| bool_1 | bool |
### Example : `function ScriptSetRadarHidden( bool_1 ) end`
## ScriptShowExitDoorMsg()

### Shows a message box in trainign when the player exits through the exit door

### Return type: void

### Example : `function ScriptShowExitDoorMsg(  ) end`
## ScriptShowFinishMsgBox()

### Shows a message box to let players know what to do next after finishing the training course.

### Return type: void

### Example : `function ScriptShowFinishMsgBox(  ) end`
## ScriptTrainingGivePlayerAmmo()

### Refills ammo to max for all weapons the player has (only works in training).

### Return type: void

### Example : `function ScriptTrainingGivePlayerAmmo(  ) end`
## SendToConsole()

### Send a string to the console as a client command

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function SendToConsole( string_1 ) end`
## SendToServerConsole()

### Send a string to the console as a server command

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function SendToServerConsole( string_1 ) end`
## SetOpvarFloatAll()

### Sets an opvar value for all players

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| string_3 | string |
| float_4 | float |
### Example : `function SetOpvarFloatAll( string_1, string_2, string_3, float_4 ) end`
## SetOpvarFloatPlayer()

### Sets an opvar value for a single player

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| string_3 | string |
| float_4 | float |
| handle_5 | handle |
### Example : `function SetOpvarFloatPlayer( string_1, string_2, string_3, float_4, handle_5 ) end`
## SetPhysAngularVelocity()

### Set Angular Velocity for VPHYS or normal object, from a vector of the axis of rotation, multiplied by the degrees of rotation per second.

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| Vector_2 | Vector |
### Example : `function SetPhysAngularVelocity( handle_1, Vector_2 ) end`
## SetQuestName()

### Set the current quest name.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function SetQuestName( string_1 ) end`
## SetQuestPhase()

### Set the current quest phase.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function SetQuestPhase( int_1 ) end`
## SetRenderingEnabled()

### Set rendering on/off for an ehandle

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| bool_2 | bool |
### Example : `function SetRenderingEnabled( ehandle_1, bool_2 ) end`
## ShowMessage()

### Print a hud message on all clients

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function ShowMessage( string_1 ) end`
## SpawnEntityFromTableAsynchronous()

### Asynchronously spawns a single entity from a table

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
| handle_3 | handle |
| handle_4 | handle |
### Example : `function SpawnEntityFromTableAsynchronous( string_1, handle_2, handle_3, handle_4 ) end`
## SpawnEntityFromTableSynchronous()

### Synchronously spawns a single entity from a table

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function SpawnEntityFromTableSynchronous( string_1, handle_2 ) end`
## SpawnEntityGroupFromTable()

### Hierarchically spawn an entity group from a set of spawn tables.

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
| bool_2 | bool |
| handle_3 | handle |
### Example : `function SpawnEntityGroupFromTable( handle_1, bool_2, handle_3 ) end`
## SpawnEntityListFromTableAsynchronous()

### Asynchronously spawn an entity group from a list of spawn tables. A callback will be triggered when the spawning is complete

### Return type: int

| name | type |
| --- | --- |
| handle_1 | handle |
| handle_2 | handle |
### Example : `function SpawnEntityListFromTableAsynchronous( handle_1, handle_2 ) end`
## SpawnEntityListFromTableSynchronous()

### Synchronously spawn an entity group from a list of spawn tables.

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function SpawnEntityListFromTableSynchronous( handle_1 ) end`
## SplineQuaternions()

### (quaternion,quaternion,float) very basic interpolation of v0 to v1 over t on [0,1]

### Return type: Quaternion

| name | type |
| --- | --- |
| Quaternion_1 | Quaternion |
| Quaternion_2 | Quaternion |
| float_3 | float |
### Example : `function SplineQuaternions( Quaternion_1, Quaternion_2, float_3 ) end`
## SplineVectors()

### (vector,vector,float) very basic interpolation of v0 to v1 over t on [0,1]

### Return type: Vector

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function SplineVectors( Vector_1, Vector_2, float_3 ) end`
## StartSoundEvent()

### Start a sound event

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function StartSoundEvent( string_1, handle_2 ) end`
## StartSoundEventFromPosition()

### Start a sound event from position

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
### Example : `function StartSoundEventFromPosition( string_1, Vector_2 ) end`
## StartSoundEventFromPositionReliable()

### Start a sound event from position with reliable delivery

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
### Example : `function StartSoundEventFromPositionReliable( string_1, Vector_2 ) end`
## StartSoundEventFromPositionUnreliable()

### Start a sound event from position with optional delivery

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
### Example : `function StartSoundEventFromPositionUnreliable( string_1, Vector_2 ) end`
## StartSoundEventReliable()

### Start a sound event with reliable delivery

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function StartSoundEventReliable( string_1, handle_2 ) end`
## StartSoundEventUnreliable()

### Start a sound event with optional delivery

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function StartSoundEventUnreliable( string_1, handle_2 ) end`
## StopEffect()

### Pass entity and effect name

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
### Example : `function StopEffect( handle_1, string_2 ) end`
## StopListeningToAllGameEvents()

### Stop listening to all game events within a specific context.

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function StopListeningToAllGameEvents( handle_1 ) end`
## StopListeningToGameEvent()

### Stop listening to a particular game event.

### Return type: bool

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function StopListeningToGameEvent( int_1 ) end`
## StopSoundEvent()

### Stops a sound event with optional delivery

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function StopSoundEvent( string_1, handle_2 ) end`
## StopSoundOn()

### Stop named sound on Entity

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function StopSoundOn( string_1, handle_2 ) end`
## Time()

### Get the current server time

### Return type: float

### Example : `function Time(  ) end`
## TraceCollideable()

### Pass table - Inputs: start, end, ent, (optional mins, maxs) -- outputs: pos, fraction, hit, startsolid, normal

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function TraceCollideable( handle_1 ) end`
## TraceHull()

### Pass table - Inputs: start, end, min, max, mask, ignore

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function TraceHull( handle_1 ) end`
## TraceLine()

### Pass table - Inputs: startpos, endpos, mask, ignore

### Return type: bool

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function TraceLine( handle_1 ) end`
## UTIL_MessageText()

### Sends colored text to one client.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| string_2 | string |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
### Example : `function UTIL_MessageText( int_1, string_2, int_3, int_4, int_5, int_6 ) end`
## UTIL_MessageTextAll()

### Sends colored text to all clients.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
| int_3 | int |
| int_4 | int |
| int_5 | int |
### Example : `function UTIL_MessageTextAll( string_1, int_2, int_3, int_4, int_5 ) end`
## UTIL_MessageTextAll_WithContext()

### Sends colored text to all clients. (Valid context keys: player_id, value, team_id)

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| handle_6 | handle |
### Example : `function UTIL_MessageTextAll_WithContext( string_1, int_2, int_3, int_4, int_5, handle_6 ) end`
## UTIL_MessageText_WithContext()

### Sends colored text to one client. (Valid context keys: player_id, value, team_id)

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| string_2 | string |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| handle_7 | handle |
### Example : `function UTIL_MessageText_WithContext( int_1, string_2, int_3, int_4, int_5, int_6, handle_7 ) end`
## UTIL_Remove()

### Removes the specified entity

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function UTIL_Remove( handle_1 ) end`
## UTIL_RemoveImmediate()

### Immediately removes the specified entity

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function UTIL_RemoveImmediate( handle_1 ) end`
## UTIL_ResetMessageText()

### Clear all message text on one client.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function UTIL_ResetMessageText( int_1 ) end`
## UTIL_ResetMessageTextAll()

### Clear all message text from all clients.

### Return type: void

### Example : `function UTIL_ResetMessageTextAll(  ) end`
## UnloadSpawnGroup()

### Unload a spawn group by name

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function UnloadSpawnGroup( string_1 ) end`
## UnloadSpawnGroupByHandle()

### Unload a spawn group by handle

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function UnloadSpawnGroupByHandle( int_1 ) end`
## UserIDToControllerHScript()

### Turn a userid integer (typically, fields named 'userid' in game events) to an HScript representing the associated player controller's script instance.

### Return type: handle

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function UserIDToControllerHScript( int_1 ) end`
## VectorToAngles()

### Get Qangles (with no roll) for a Vector.

### Return type: QAngle

| name | type |
| --- | --- |
| Vector_1 | Vector |
### Example : `function VectorToAngles( Vector_1 ) end`
## Warning()

### Print a warning

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Warning( string_1 ) end`
## cvar_getf()

### Gets the value of the given cvar, as a float.

### Return type: float

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function cvar_getf( string_1 ) end`
## cvar_setf()

### Sets the value of the given cvar, as a float.

### Return type: bool

| name | type |
| --- | --- |
| string_1 | string |
| float_2 | float |
### Example : `function cvar_setf( string_1, float_2 ) end`
