
# Table of contents (Classes)

1. [Global](#Global)
2. [CBaseAnimGraph](#CBaseAnimGraph)
3. [CBaseEntity](#CBaseEntity)
4. [CBaseFlex](#CBaseFlex)
5. [CBaseModelEntity](#CBaseModelEntity)
6. [CBasePlayerController](#CBasePlayerController)
7. [CBasePlayerPawn](#CBasePlayerPawn)
8. [CBaseTrigger](#CBaseTrigger)
9. [CBodyComponent](#CBodyComponent)
10. [CCustomGameEventManager](#CCustomGameEventManager)
11. [CDebugOverlayScriptHelper](#CDebugOverlayScriptHelper)
12. [CEntities](#CEntities)
13. [CEntityInstance](#CEntityInstance)
14. [CEnvEntityMaker](#CEnvEntityMaker)
15. [CEnvProjectedTexture](#CEnvProjectedTexture)
16. [CHostage](#CHostage)
17. [CInfoData](#CInfoData)
18. [CInfoWorldLayer](#CInfoWorldLayer)
19. [CLogicRelay](#CLogicRelay)
20. [CMarkupVolumeTagged](#CMarkupVolumeTagged)
21. [CNativeOutputs](#CNativeOutputs)
22. [CPhysicsProp](#CPhysicsProp)
23. [CPointClientUIWorldPanel](#CPointClientUIWorldPanel)
24. [CPointTemplate](#CPointTemplate)
25. [CPointWorldText](#CPointWorldText)
26. [CSceneEntity](#CSceneEntity)
27. [CScriptKeyValues](#CScriptKeyValues)
28. [CScriptParticleManager](#CScriptParticleManager)
29. [CScriptPrecacheContext](#CScriptPrecacheContext)
30. [Convars](#Convars)
31. [GlobalSys](#GlobalSys)
32. [SteamInfo](#SteamInfo)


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


# CBaseAnimGraph

## CBaseAnimGraph:GetGraphParameter()

### Get the value of the given animGraph parameter

### Return type: table

| name | type |
| --- | --- |
| pszParam | string |
### Example : `function CBaseAnimGraph:GetGraphParameter( pszParam ) end`
## CBaseAnimGraph:SetGraphLookTarget()

### Pass the desired look target in world space to the graph

### Return type: void

| name | type |
| --- | --- |
| vValue | Vector |
### Example : `function CBaseAnimGraph:SetGraphLookTarget( vValue ) end`
## CBaseAnimGraph:SetGraphParameter()

### Set the specific param value, type is inferred from the type in script

### Return type: void

| name | type |
| --- | --- |
| pszParam | string |
| svArg | table |
### Example : `function CBaseAnimGraph:SetGraphParameter( pszParam, svArg ) end`
## CBaseAnimGraph:SetGraphParameterBool()

### Set the specific param on or off

### Return type: void

| name | type |
| --- | --- |
| szName | string |
| bValue | bool |
### Example : `function CBaseAnimGraph:SetGraphParameterBool( szName, bValue ) end`
## CBaseAnimGraph:SetGraphParameterEnum()

### Pass the enum (int) value to the specified param

### Return type: void

| name | type |
| --- | --- |
| szName | string |
| nValue | int |
### Example : `function CBaseAnimGraph:SetGraphParameterEnum( szName, nValue ) end`
## CBaseAnimGraph:SetGraphParameterFloat()

### Pass the float value to the specified param

### Return type: void

| name | type |
| --- | --- |
| szName | string |
| flValue | float |
### Example : `function CBaseAnimGraph:SetGraphParameterFloat( szName, flValue ) end`
## CBaseAnimGraph:SetGraphParameterInt()

### Pass the int value to the specified param

### Return type: void

| name | type |
| --- | --- |
| szName | string |
| nValue | int |
### Example : `function CBaseAnimGraph:SetGraphParameterInt( szName, nValue ) end`
## CBaseAnimGraph:SetGraphParameterVector()

### Pass the vector value to the specified param in the graph

### Return type: void

| name | type |
| --- | --- |
| szName | string |
| vValue | Vector |
### Example : `function CBaseAnimGraph:SetGraphParameterVector( szName, vValue ) end`
# CBaseEntity

## CBaseEntity:AddEffects()

### AddEffects( int ): Adds the render effect flag.

### Return type: void

| name | type |
| --- | --- |
| nFlags | int |
### Example : `function CBaseEntity:AddEffects( nFlags ) end`
## CBaseEntity:ApplyAbsVelocityImpulse()

### Apply a Velocity Impulse

### Return type: void

| name | type |
| --- | --- |
| vecImpulse | Vector |
### Example : `function CBaseEntity:ApplyAbsVelocityImpulse( vecImpulse ) end`
## CBaseEntity:ApplyLocalAngularVelocityImpulse()

### Apply an Ang Velocity Impulse

### Return type: void

| name | type |
| --- | --- |
| angImpulse | Vector |
### Example : `function CBaseEntity:ApplyLocalAngularVelocityImpulse( angImpulse ) end`
## CBaseEntity:Attribute_GetFloatValue()

### Get float value for an entity attribute.

### Return type: float

| name | type |
| --- | --- |
| pName | string |
| flDefault | float |
### Example : `function CBaseEntity:Attribute_GetFloatValue( pName, flDefault ) end`
## CBaseEntity:Attribute_GetIntValue()

### Get int value for an entity attribute.

### Return type: int

| name | type |
| --- | --- |
| pName | string |
| nDefault | int |
### Example : `function CBaseEntity:Attribute_GetIntValue( pName, nDefault ) end`
## CBaseEntity:Attribute_SetFloatValue()

### Set float value for an entity attribute.

### Return type: void

| name | type |
| --- | --- |
| pName | string |
| flValue | float |
### Example : `function CBaseEntity:Attribute_SetFloatValue( pName, flValue ) end`
## CBaseEntity:Attribute_SetIntValue()

### Set int value for an entity attribute.

### Return type: void

| name | type |
| --- | --- |
| pName | string |
| nValue | int |
### Example : `function CBaseEntity:Attribute_SetIntValue( pName, nValue ) end`
## CBaseEntity:DeleteAttribute()

### Delete an entity attribute.

### Return type: void

| name | type |
| --- | --- |
| pName | string |
### Example : `function CBaseEntity:DeleteAttribute( pName ) end`
## CBaseEntity:EmitSound()

### Plays a sound from this entity.

### Return type: void

| name | type |
| --- | --- |
| soundname | string |
### Example : `function CBaseEntity:EmitSound( soundname ) end`
## CBaseEntity:EmitSoundParams()

### Plays/modifies a sound from this entity. changes sound if nPitch and/or flVol or flSoundTime is > 0.

### Return type: void

| name | type |
| --- | --- |
| soundname | string |
| nPitch | int |
| flVolume | float |
| flDelay | float |
### Example : `function CBaseEntity:EmitSoundParams( soundname, nPitch, flVolume, flDelay ) end`
## CBaseEntity:EyeAngles()

### Get the qangles that this entity is looking at.

### Return type: QAngle

### Example : `function CBaseEntity:EyeAngles(  ) end`
## CBaseEntity:EyePosition()

### Get vector to eye position - absolute coords.

### Return type: Vector

### Example : `function CBaseEntity:EyePosition(  ) end`
## CBaseEntity:FirstMoveChild()

### 

### Return type: handle

### Example : `function CBaseEntity:FirstMoveChild(  ) end`
## CBaseEntity:FollowEntity()

### hEntity to follow, bool bBoneMerge

### Return type: void

| name | type |
| --- | --- |
| hEnt | handle |
| bBoneMerge | bool |
### Example : `function CBaseEntity:FollowEntity( hEnt, bBoneMerge ) end`
## CBaseEntity:FollowEntityMerge()

### hEntity to follow, string BoneOrAttachName

### Return type: void

| name | type |
| --- | --- |
| hEnt | handle |
| pszBoneOrAttachName | string |
### Example : `function CBaseEntity:FollowEntityMerge( hEnt, pszBoneOrAttachName ) end`
## CBaseEntity:GatherCriteria()

### Returns a table containing the criteria that would be used for response queries on this entity. This is the same as the table that is passed to response rule script function callbacks.

### Return type: void

| name | type |
| --- | --- |
| hResult | handle |
### Example : `function CBaseEntity:GatherCriteria( hResult ) end`
## CBaseEntity:GetAbsOrigin()

### 

### Return type: Vector

### Example : `function CBaseEntity:GetAbsOrigin(  ) end`
## CBaseEntity:GetAbsScale()

### 

### Return type: float

### Example : `function CBaseEntity:GetAbsScale(  ) end`
## CBaseEntity:GetAngles()

### 

### Return type: QAngle

### Example : `function CBaseEntity:GetAngles(  ) end`
## CBaseEntity:GetAnglesAsVector()

### Get entity pitch, yaw, roll as a vector.

### Return type: Vector

### Example : `function CBaseEntity:GetAnglesAsVector(  ) end`
## CBaseEntity:GetAngularVelocity()

### Get the local angular velocity - returns a vector of pitch,yaw,roll

### Return type: Vector

### Example : `function CBaseEntity:GetAngularVelocity(  ) end`
## CBaseEntity:GetBaseVelocity()

### Get Base? velocity.

### Return type: Vector

### Example : `function CBaseEntity:GetBaseVelocity(  ) end`
## CBaseEntity:GetBoundingMaxs()

### Get a vector containing max bounds, centered on object.

### Return type: Vector

### Example : `function CBaseEntity:GetBoundingMaxs(  ) end`
## CBaseEntity:GetBoundingMins()

### Get a vector containing min bounds, centered on object.

### Return type: Vector

### Example : `function CBaseEntity:GetBoundingMins(  ) end`
## CBaseEntity:GetBounds()

### Get a table containing the 'Mins' & 'Maxs' vector bounds, centered on object.

### Return type: table

### Example : `function CBaseEntity:GetBounds(  ) end`
## CBaseEntity:GetCenter()

### Get vector to center of object - absolute coords

### Return type: Vector

### Example : `function CBaseEntity:GetCenter(  ) end`
## CBaseEntity:GetChildren()

### Get the entities parented to this entity.

### Return type: handle

### Example : `function CBaseEntity:GetChildren(  ) end`
## CBaseEntity:GetContext()

### GetContext( name ): looks up a context and returns it if available. May return string, float, or null (if the context isn't found).

### Return type: table

| name | type |
| --- | --- |
| name | string |
### Example : `function CBaseEntity:GetContext( name ) end`
## CBaseEntity:GetForwardVector()

### Get the forward vector of the entity.

### Return type: Vector

### Example : `function CBaseEntity:GetForwardVector(  ) end`
## CBaseEntity:GetHealth()

### Get the health of this entity.

### Return type: int

### Example : `function CBaseEntity:GetHealth(  ) end`
## CBaseEntity:GetLeftVector()

### Get the left vector of the entity.

### Return type: Vector

### Example : `function CBaseEntity:GetLeftVector(  ) end`
## CBaseEntity:GetLocalAngles()

### Get entity local pitch, yaw, roll as a QAngle

### Return type: QAngle

### Example : `function CBaseEntity:GetLocalAngles(  ) end`
## CBaseEntity:GetLocalAngularVelocity()

### Maybe local angvel

### Return type: QAngle

### Example : `function CBaseEntity:GetLocalAngularVelocity(  ) end`
## CBaseEntity:GetLocalOrigin()

### Get entity local origin as a Vector

### Return type: Vector

### Example : `function CBaseEntity:GetLocalOrigin(  ) end`
## CBaseEntity:GetLocalScale()

### 

### Return type: float

### Example : `function CBaseEntity:GetLocalScale(  ) end`
## CBaseEntity:GetLocalVelocity()

### Get Entity relative velocity.

### Return type: Vector

### Example : `function CBaseEntity:GetLocalVelocity(  ) end`
## CBaseEntity:GetMass()

### Get the mass of an entity. (returns 0 if it doesn't have a physics object)

### Return type: float

### Example : `function CBaseEntity:GetMass(  ) end`
## CBaseEntity:GetMaxHealth()

### Get the maximum health of this entity.

### Return type: int

### Example : `function CBaseEntity:GetMaxHealth(  ) end`
## CBaseEntity:GetModelName()

### Returns the name of the model.

### Return type: string

### Example : `function CBaseEntity:GetModelName(  ) end`
## CBaseEntity:GetMoveParent()

### If in hierarchy, retrieves the entity's parent.

### Return type: handle

### Example : `function CBaseEntity:GetMoveParent(  ) end`
## CBaseEntity:GetOrigin()

### 

### Return type: Vector

### Example : `function CBaseEntity:GetOrigin(  ) end`
## CBaseEntity:GetOwner()

### Gets this entity's owner

### Return type: handle

### Example : `function CBaseEntity:GetOwner(  ) end`
## CBaseEntity:GetOwnerEntity()

### Get the owner entity, if there is one

### Return type: handle

### Example : `function CBaseEntity:GetOwnerEntity(  ) end`
## CBaseEntity:GetRightVector()

### Get the right vector of the entity. WARNING: This produces a left-handed coordinate system. Use GetLeftVector instead (which is aligned with the y axis of the entity).

### Return type: Vector

### Example : `function CBaseEntity:GetRightVector(  ) end`
## CBaseEntity:GetRootMoveParent()

### If in hierarchy, walks up the hierarchy to find the root parent.

### Return type: handle

### Example : `function CBaseEntity:GetRootMoveParent(  ) end`
## CBaseEntity:GetSoundDuration()

### Returns float duration of the sound. Takes soundname and optional actormodelname.

### Return type: float

| name | type |
| --- | --- |
| soundname | string |
| actormodel | string |
### Example : `function CBaseEntity:GetSoundDuration( soundname, actormodel ) end`
## CBaseEntity:GetSpawnGroupHandle()

### Returns the spawn group handle of this entity

### Return type: int

### Example : `function CBaseEntity:GetSpawnGroupHandle(  ) end`
## CBaseEntity:GetTeam()

### Get the team number of this entity.

### Return type: int

### Example : `function CBaseEntity:GetTeam(  ) end`
## CBaseEntity:GetTeamNumber()

### Get the team number of this entity.

### Return type: int

### Example : `function CBaseEntity:GetTeamNumber(  ) end`
## CBaseEntity:GetUpVector()

### Get the up vector of the entity.

### Return type: Vector

### Example : `function CBaseEntity:GetUpVector(  ) end`
## CBaseEntity:GetVelocity()

### 

### Return type: Vector

### Example : `function CBaseEntity:GetVelocity(  ) end`
## CBaseEntity:HasAttribute()

### See if an entity has a particular attribute.

### Return type: bool

| name | type |
| --- | --- |
| pName | string |
### Example : `function CBaseEntity:HasAttribute( pName ) end`
## CBaseEntity:IsAlive()

### Is this entity alive?

### Return type: bool

### Example : `function CBaseEntity:IsAlive(  ) end`
## CBaseEntity:IsNPC()

### Is this entity an CAI_BaseNPC?

### Return type: bool

### Example : `function CBaseEntity:IsNPC(  ) end`
## CBaseEntity:IsPlayerController()

### Is this entity a player controller?

### Return type: bool

### Example : `function CBaseEntity:IsPlayerController(  ) end`
## CBaseEntity:IsPlayerPawn()

### Is this entity a player pawn?

### Return type: bool

### Example : `function CBaseEntity:IsPlayerPawn(  ) end`
## CBaseEntity:Kill()

### 

### Return type: void

### Example : `function CBaseEntity:Kill(  ) end`
## CBaseEntity:NextMovePeer()

### 

### Return type: handle

### Example : `function CBaseEntity:NextMovePeer(  ) end`
## CBaseEntity:OverrideFriction()

### Takes duration, value for a temporary override.

### Return type: void

| name | type |
| --- | --- |
| duration | float |
| friction | float |
### Example : `function CBaseEntity:OverrideFriction( duration, friction ) end`
## CBaseEntity:PrecacheScriptSound()

### Precache a sound for later playing.

### Return type: void

| name | type |
| --- | --- |
| soundname | string |
### Example : `function CBaseEntity:PrecacheScriptSound( soundname ) end`
## CBaseEntity:RemoveEffects()

### RemoveEffects( int ): Removes the render effect flag.

### Return type: void

| name | type |
| --- | --- |
| nFlags | int |
### Example : `function CBaseEntity:RemoveEffects( nFlags ) end`
## CBaseEntity:SetAbsAngles()

### Set entity pitch, yaw, roll by component.

### Return type: void

| name | type |
| --- | --- |
| fPitch | float |
| fYaw | float |
| fRoll | float |
### Example : `function CBaseEntity:SetAbsAngles( fPitch, fYaw, fRoll ) end`
## CBaseEntity:SetAbsOrigin()

### 

### Return type: void

| name | type |
| --- | --- |
| origin | Vector |
### Example : `function CBaseEntity:SetAbsOrigin( origin ) end`
## CBaseEntity:SetAbsScale()

### 

### Return type: void

| name | type |
| --- | --- |
| flScale | float |
### Example : `function CBaseEntity:SetAbsScale( flScale ) end`
## CBaseEntity:SetAngles()

### Set entity pitch, yaw, roll by component.

### Return type: void

| name | type |
| --- | --- |
| fPitch | float |
| fYaw | float |
| fRoll | float |
### Example : `function CBaseEntity:SetAngles( fPitch, fYaw, fRoll ) end`
## CBaseEntity:SetAngularVelocity()

### Set the local angular velocity - takes float pitch,yaw,roll velocities

### Return type: void

| name | type |
| --- | --- |
| pitchVel | float |
| yawVel | float |
| rollVel | float |
### Example : `function CBaseEntity:SetAngularVelocity( pitchVel, yawVel, rollVel ) end`
## CBaseEntity:SetConstraint()

### Set the position of the constraint.

### Return type: void

| name | type |
| --- | --- |
| vPos | Vector |
### Example : `function CBaseEntity:SetConstraint( vPos ) end`
## CBaseEntity:SetContext()

### SetContext( name , value, duration ): store any key/value pair in this entity's dialog contexts. Value must be a string. Will last for duration (set 0 to mean 'forever').

### Return type: void

| name | type |
| --- | --- |
| pName | string |
| pValue | string |
| duration | float |
### Example : `function CBaseEntity:SetContext( pName, pValue, duration ) end`
## CBaseEntity:SetContextNum()

### SetContextNum( name , value, duration ): store any key/value pair in this entity's dialog contexts. Value must be a number (int or float). Will last for duration (set 0 to mean 'forever').

### Return type: void

| name | type |
| --- | --- |
| pName | string |
| fValue | float |
| duration | float |
### Example : `function CBaseEntity:SetContextNum( pName, fValue, duration ) end`
## CBaseEntity:SetContextThink()

### Set a think function on this entity.

### Return type: void

| name | type |
| --- | --- |
| pszContextName | string |
| hThinkFunc | handle |
| flInterval | float |
### Example : `function CBaseEntity:SetContextThink( pszContextName, hThinkFunc, flInterval ) end`
## CBaseEntity:SetEntityName()

### Set the name of an entity.

### Return type: void

| name | type |
| --- | --- |
| pName | string |
### Example : `function CBaseEntity:SetEntityName( pName ) end`
## CBaseEntity:SetForwardVector()

### Set the orientation of the entity to have this forward vector.

### Return type: void

| name | type |
| --- | --- |
| v | Vector |
### Example : `function CBaseEntity:SetForwardVector( v ) end`
## CBaseEntity:SetFriction()

### Set PLAYER friction, ignored for objects.

### Return type: void

| name | type |
| --- | --- |
| flFriction | float |
### Example : `function CBaseEntity:SetFriction( flFriction ) end`
## CBaseEntity:SetGravity()

### Set PLAYER gravity, ignored for objects.

### Return type: void

| name | type |
| --- | --- |
| flGravity | float |
### Example : `function CBaseEntity:SetGravity( flGravity ) end`
## CBaseEntity:SetHealth()

### Set the health of this entity.

### Return type: void

| name | type |
| --- | --- |
| nHealth | int |
### Example : `function CBaseEntity:SetHealth( nHealth ) end`
## CBaseEntity:SetLocalAngles()

### Set entity local pitch, yaw, roll by component

### Return type: void

| name | type |
| --- | --- |
| fPitch | float |
| fYaw | float |
| fRoll | float |
### Example : `function CBaseEntity:SetLocalAngles( fPitch, fYaw, fRoll ) end`
## CBaseEntity:SetLocalOrigin()

### Set entity local origin from a Vector

### Return type: void

| name | type |
| --- | --- |
| origin | Vector |
### Example : `function CBaseEntity:SetLocalOrigin( origin ) end`
## CBaseEntity:SetLocalScale()

### 

### Return type: void

| name | type |
| --- | --- |
| flScale | float |
### Example : `function CBaseEntity:SetLocalScale( flScale ) end`
## CBaseEntity:SetMass()

### Set the mass of an entity. (does nothing if it doesn't have a physics object)

### Return type: void

| name | type |
| --- | --- |
| flMass | float |
### Example : `function CBaseEntity:SetMass( flMass ) end`
## CBaseEntity:SetMaxHealth()

### Set the maximum health of this entity.

### Return type: void

| name | type |
| --- | --- |
| amt | int |
### Example : `function CBaseEntity:SetMaxHealth( amt ) end`
## CBaseEntity:SetOrigin()

### 

### Return type: void

| name | type |
| --- | --- |
| v | Vector |
### Example : `function CBaseEntity:SetOrigin( v ) end`
## CBaseEntity:SetOwner()

### Sets this entity's owner

### Return type: void

| name | type |
| --- | --- |
| pOwner | handle |
### Example : `function CBaseEntity:SetOwner( pOwner ) end`
## CBaseEntity:SetParent()

### Set the parent for this entity.

### Return type: void

| name | type |
| --- | --- |
| hParent | handle |
| pAttachmentname | string |
### Example : `function CBaseEntity:SetParent( hParent, pAttachmentname ) end`
## CBaseEntity:SetTeam()

### 

### Return type: void

| name | type |
| --- | --- |
| iTeamNum | int |
### Example : `function CBaseEntity:SetTeam( iTeamNum ) end`
## CBaseEntity:SetVelocity()

### 

### Return type: void

| name | type |
| --- | --- |
| vecVelocity | Vector |
### Example : `function CBaseEntity:SetVelocity( vecVelocity ) end`
## CBaseEntity:StopSound()

### Stops a named sound playing from this entity.

### Return type: void

| name | type |
| --- | --- |
| soundname | string |
### Example : `function CBaseEntity:StopSound( soundname ) end`
## CBaseEntity:TakeDamage()

### Apply damage to this entity. Use CreateDamageInfo() to create a damageinfo object.

### Return type: int

| name | type |
| --- | --- |
| hInfo | handle |
### Example : `function CBaseEntity:TakeDamage( hInfo ) end`
## CBaseEntity:TransformPointEntityToWorld()

### Returns the input Vector transformed from entity to world space

### Return type: Vector

| name | type |
| --- | --- |
| vPoint | Vector |
### Example : `function CBaseEntity:TransformPointEntityToWorld( vPoint ) end`
## CBaseEntity:TransformPointWorldToEntity()

### Returns the input Vector transformed from world to entity space

### Return type: Vector

| name | type |
| --- | --- |
| vPoint | Vector |
### Example : `function CBaseEntity:TransformPointWorldToEntity( vPoint ) end`
## CBaseEntity:Trigger()

### Fires off this entity's OnTrigger responses.

### Return type: void

### Example : `function CBaseEntity:Trigger(  ) end`
## CBaseEntity:ValidatePrivateScriptScope()

### Validates the private script scope and creates it if one doesn't exist.

### Return type: void

### Example : `function CBaseEntity:ValidatePrivateScriptScope(  ) end`
# CBaseFlex

## CBaseFlex:GetCurrentScene()

### Returns the instance of the oldest active scene entity (if any).

### Return type: handle

### Example : `function CBaseFlex:GetCurrentScene(  ) end`
## CBaseFlex:GetSceneByIndex()

### Returns the instance of the scene entity at the specified index.

### Return type: handle

| name | type |
| --- | --- |
| index | int |
### Example : `function CBaseFlex:GetSceneByIndex( index ) end`
## CBaseFlex:ScriptPlayScene()

### ( vcd file, delay ) - play specified vcd file

### Return type: float

| name | type |
| --- | --- |
| pszScene | string |
| flDelay | float |
### Example : `function CBaseFlex:ScriptPlayScene( pszScene, flDelay ) end`
# CBaseModelEntity

## CBaseModelEntity:GetAttachmentAngles()

### Get the attachment id's angles as a p,y,r vector.

### Return type: Vector

| name | type |
| --- | --- |
| iAttachment | int |
### Example : `function CBaseModelEntity:GetAttachmentAngles( iAttachment ) end`
## CBaseModelEntity:GetAttachmentForward()

### Get the attachment id's forward vector.

### Return type: Vector

| name | type |
| --- | --- |
| iAttachment | int |
### Example : `function CBaseModelEntity:GetAttachmentForward( iAttachment ) end`
## CBaseModelEntity:GetAttachmentOrigin()

### Get the attachment id's origin vector.

### Return type: Vector

| name | type |
| --- | --- |
| iAttachment | int |
### Example : `function CBaseModelEntity:GetAttachmentOrigin( iAttachment ) end`
## CBaseModelEntity:GetMaterialGroupHash()

### GetMaterialGroupHash(): Get the material group hash of this entity.

### Return type: unsigned

### Example : `function CBaseModelEntity:GetMaterialGroupHash(  ) end`
## CBaseModelEntity:GetMaterialGroupMask()

### GetMaterialGroupMask(): Get the mesh group mask of this entity.

### Return type: uint64

### Example : `function CBaseModelEntity:GetMaterialGroupMask(  ) end`
## CBaseModelEntity:GetModelScale()

### Get scale of entity's model.

### Return type: float

### Example : `function CBaseModelEntity:GetModelScale(  ) end`
## CBaseModelEntity:GetRenderAlpha()

### GetRenderAlpha(): Get the alpha modulation of this entity.

### Return type: int

### Example : `function CBaseModelEntity:GetRenderAlpha(  ) end`
## CBaseModelEntity:GetRenderColor()

### GetRenderColor(): Get the render color of the entity.

### Return type: Vector

### Example : `function CBaseModelEntity:GetRenderColor(  ) end`
## CBaseModelEntity:ScriptLookupAttachment()

### Get the named attachment id.

### Return type: int

| name | type |
| --- | --- |
| pAttachmentName | string |
### Example : `function CBaseModelEntity:ScriptLookupAttachment( pAttachmentName ) end`
## CBaseModelEntity:SetBodygroup()

### Sets a bodygroup.

### Return type: void

| name | type |
| --- | --- |
| iGroup | int |
| iValue | int |
### Example : `function CBaseModelEntity:SetBodygroup( iGroup, iValue ) end`
## CBaseModelEntity:SetBodygroupByName()

### Sets a bodygroup by name.

### Return type: void

| name | type |
| --- | --- |
| pName | string |
| iValue | int |
### Example : `function CBaseModelEntity:SetBodygroupByName( pName, iValue ) end`
## CBaseModelEntity:SetLightGroup()

### SetLightGroup( string ): Sets the light group of the entity.

### Return type: void

| name | type |
| --- | --- |
| pLightGroup | string |
### Example : `function CBaseModelEntity:SetLightGroup( pLightGroup ) end`
## CBaseModelEntity:SetMaterialGroup()

### SetMaterialGroup( string ): Set the material group of this entity.

### Return type: void

| name | type |
| --- | --- |
| pMaterialGroup | string |
### Example : `function CBaseModelEntity:SetMaterialGroup( pMaterialGroup ) end`
## CBaseModelEntity:SetMaterialGroupHash()

### SetMaterialGroupHash( uint32 ): Set the material group hash of this entity.

### Return type: void

| name | type |
| --- | --- |
| nHash | unsigned |
### Example : `function CBaseModelEntity:SetMaterialGroupHash( nHash ) end`
## CBaseModelEntity:SetMaterialGroupMask()

### SetMaterialGroupMask( uint64 ): Set the mesh group mask of this entity.

### Return type: void

| name | type |
| --- | --- |
| nMeshGroupMask | uint64 |
### Example : `function CBaseModelEntity:SetMaterialGroupMask( nMeshGroupMask ) end`
## CBaseModelEntity:SetModel()

### 

### Return type: void

| name | type |
| --- | --- |
| pModelName | string |
### Example : `function CBaseModelEntity:SetModel( pModelName ) end`
## CBaseModelEntity:SetModelScale()

### Set scale of entity's model.

### Return type: void

| name | type |
| --- | --- |
| flScale | float |
### Example : `function CBaseModelEntity:SetModelScale( flScale ) end`
## CBaseModelEntity:SetRenderAlpha()

### SetRenderAlpha( int ): Set the alpha modulation of this entity.

### Return type: void

| name | type |
| --- | --- |
| nAlpha | int |
### Example : `function CBaseModelEntity:SetRenderAlpha( nAlpha ) end`
## CBaseModelEntity:SetRenderColor()

### SetRenderColor( r, g, b ): Sets the render color of the entity.

### Return type: void

| name | type |
| --- | --- |
| r | int |
| g | int |
| b | int |
### Example : `function CBaseModelEntity:SetRenderColor( r, g, b ) end`
## CBaseModelEntity:SetRenderMode()

### SetRenderMode( int ): Sets the render mode of the entity.

### Return type: void

| name | type |
| --- | --- |
| nMode | int |
### Example : `function CBaseModelEntity:SetRenderMode( nMode ) end`
## CBaseModelEntity:SetSingleMeshGroup()

### SetSingleMeshGroup( string ): Set a single mesh group for this entity.

### Return type: void

| name | type |
| --- | --- |
| pMeshGroupName | string |
### Example : `function CBaseModelEntity:SetSingleMeshGroup( pMeshGroupName ) end`
## CBaseModelEntity:SetSize()

### 

### Return type: void

| name | type |
| --- | --- |
| mins | Vector |
| maxs | Vector |
### Example : `function CBaseModelEntity:SetSize( mins, maxs ) end`
## CBaseModelEntity:SetSkin()

### Set skin (int).

### Return type: void

| name | type |
| --- | --- |
| iSkin | int |
### Example : `function CBaseModelEntity:SetSkin( iSkin ) end`
# CBasePlayerController

## CBasePlayerController:GetPawn()

### Returns the pawn for this controller ]]

### Return type: handle

### Example : `function CBasePlayerController:GetPawn(  ) end`
# CBasePlayerPawn

## CBasePlayerPawn:GetController()

### Returns the controller for this pawn ]]

### Return type: handle

### Example : `function CBasePlayerPawn:GetController(  ) end`
## CBasePlayerPawn:GetEquippedWeapons()

### Returns an array of all the equipped weapons ]]

### Return type: table

### Example : `function CBasePlayerPawn:GetEquippedWeapons(  ) end`
## CBasePlayerPawn:GetWeaponCount()

### Gets the number of weapons currently equipped ]]

### Return type: int

### Example : `function CBasePlayerPawn:GetWeaponCount(  ) end`
## CBasePlayerPawn:IsNoclipping()

### Returns true if the player is in noclip mode.

### Return type: bool

### Example : `function CBasePlayerPawn:IsNoclipping(  ) end`
# CBaseTrigger

## CBaseTrigger:Disable()

### Disable's the trigger

### Return type: void

### Example : `function CBaseTrigger:Disable(  ) end`
## CBaseTrigger:Enable()

### Enable the trigger

### Return type: void

### Example : `function CBaseTrigger:Enable(  ) end`
## CBaseTrigger:IsTouching()

### Checks whether the passed entity is touching the trigger.

### Return type: bool

| name | type |
| --- | --- |
| hEnt | handle |
### Example : `function CBaseTrigger:IsTouching( hEnt ) end`
# CBodyComponent

## CBodyComponent:AddImpulseAtPosition()

### Apply an impulse at a worldspace position to the physics

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
### Example : `function CBodyComponent:AddImpulseAtPosition( Vector_1, Vector_2 ) end`
## CBodyComponent:AddVelocity()

### Add linear and angular velocity to the physics object

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
### Example : `function CBodyComponent:AddVelocity( Vector_1, Vector_2 ) end`
## CBodyComponent:DetachFromParent()

### Detach from its parent

### Return type: void

### Example : `function CBodyComponent:DetachFromParent(  ) end`
## CBodyComponent:GetSequence()

### Returns the active sequence

### Return type: int

### Example : `function CBodyComponent:GetSequence(  ) end`
## CBodyComponent:IsAttachedToParent()

### Is attached to parent

### Return type: bool

### Example : `function CBodyComponent:IsAttachedToParent(  ) end`
## CBodyComponent:LookupSequence()

### Returns a sequence id given a name

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CBodyComponent:LookupSequence( string_1 ) end`
## CBodyComponent:SequenceDuration()

### Returns the duration in seconds of the specified sequence

### Return type: float

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CBodyComponent:SequenceDuration( string_1 ) end`
## CBodyComponent:SetAngularVelocity()

### 

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
### Example : `function CBodyComponent:SetAngularVelocity( Vector_1 ) end`
## CBodyComponent:SetMaterialGroup()

### 

### Return type: void

| name | type |
| --- | --- |
| utlstringtoken_1 | utlstringtoken |
### Example : `function CBodyComponent:SetMaterialGroup( utlstringtoken_1 ) end`
## CBodyComponent:SetVelocity()

### 

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
### Example : `function CBodyComponent:SetVelocity( Vector_1 ) end`
# CCustomGameEventManager

## CCustomGameEventManager:RegisterListener()

### ( string EventName, func CallbackFunction ) - Register a callback to be called when a particular custom event arrives. Returns a listener ID that can be used to unregister later.

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function CCustomGameEventManager:RegisterListener( string_1, handle_2 ) end`
## CCustomGameEventManager:Send_ServerToAllClients()

### ( string EventName, table EventData )

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function CCustomGameEventManager:Send_ServerToAllClients( string_1, handle_2 ) end`
## CCustomGameEventManager:Send_ServerToPlayer()

### ( Entity Player, string EventName, table EventData )

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| handle_3 | handle |
### Example : `function CCustomGameEventManager:Send_ServerToPlayer( handle_1, string_2, handle_3 ) end`
## CCustomGameEventManager:Send_ServerToTeam()

### ( int TeamNumber, string EventName, table EventData )

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| string_2 | string |
| handle_3 | handle |
### Example : `function CCustomGameEventManager:Send_ServerToTeam( int_1, string_2, handle_3 ) end`
## CCustomGameEventManager:UnregisterListener()

### ( int ListnerID ) - Unregister a specific listener

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CCustomGameEventManager:UnregisterListener( int_1 ) end`
# CDebugOverlayScriptHelper

## CDebugOverlayScriptHelper:Axis()

### Draws an axis. Specify origin + orientation in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| <unknown>_2 | <unknown> |
| float_3 | float |
| bool_4 | bool |
| float_5 | float |
### Example : `function CDebugOverlayScriptHelper:Axis( Vector_1, <unknown>_2, float_3, bool_4, float_5 ) end`
## CDebugOverlayScriptHelper:Box()

### Draws a world-space axis-aligned box. Specify bounds in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:Box( Vector_1, Vector_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:BoxAngles()

### Draws an oriented box at the origin. Specify bounds in local space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
| <unknown>_4 | <unknown> |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:BoxAngles( Vector_1, Vector_2, Vector_3, <unknown>_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
## CDebugOverlayScriptHelper:Capsule()

### Draws a capsule. Specify base in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| <unknown>_2 | <unknown> |
| float_3 | float |
| float_4 | float |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:Capsule( Vector_1, <unknown>_2, float_3, float_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
## CDebugOverlayScriptHelper:Circle()

### Draws a circle. Specify center in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| <unknown>_2 | <unknown> |
| float_3 | float |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:Circle( Vector_1, <unknown>_2, float_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:CircleScreenOriented()

### Draws a circle oriented to the screen. Specify center in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:CircleScreenOriented( Vector_1, float_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:Cone()

### Draws a wireframe cone. Specify endpoint and direction in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| float_4 | float |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:Cone( Vector_1, Vector_2, float_3, float_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
## CDebugOverlayScriptHelper:Cross()

### Draws a screen-aligned cross. Specify origin in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:Cross( Vector_1, float_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:Cross3D()

### Draws a world-aligned cross. Specify origin in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:Cross3D( Vector_1, float_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:Cross3DOriented()

### Draws an oriented cross. Specify origin in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| <unknown>_2 | <unknown> |
| float_3 | float |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:Cross3DOriented( Vector_1, <unknown>_2, float_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:DrawTickMarkedLine()

### Draws a dashed line. Specify endpoints in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:DrawTickMarkedLine( Vector_1, Vector_2, float_3, int_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
## CDebugOverlayScriptHelper:EntityAttachments()

### Draws the attachments of the entity

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| float_2 | float |
| float_3 | float |
### Example : `function CDebugOverlayScriptHelper:EntityAttachments( ehandle_1, float_2, float_3 ) end`
## CDebugOverlayScriptHelper:EntityAxis()

### Draws the axis of the entity origin

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| float_2 | float |
| bool_3 | bool |
| float_4 | float |
### Example : `function CDebugOverlayScriptHelper:EntityAxis( ehandle_1, float_2, bool_3, float_4 ) end`
## CDebugOverlayScriptHelper:EntityBounds()

### Draws bounds of an entity

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| int_2 | int |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| bool_6 | bool |
| float_7 | float |
### Example : `function CDebugOverlayScriptHelper:EntityBounds( ehandle_1, int_2, int_3, int_4, int_5, bool_6, float_7 ) end`
## CDebugOverlayScriptHelper:EntitySkeleton()

### Draws the skeleton of the entity

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| float_2 | float |
### Example : `function CDebugOverlayScriptHelper:EntitySkeleton( ehandle_1, float_2 ) end`
## CDebugOverlayScriptHelper:EntityText()

### Draws text on an entity

### Return type: void

| name | type |
| --- | --- |
| ehandle_1 | ehandle |
| int_2 | int |
| string_3 | string |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:EntityText( ehandle_1, int_2, string_3, int_4, int_5, int_6, int_7, float_8 ) end`
## CDebugOverlayScriptHelper:FilledRect2D()

### Draws a screen-space filled 2D rectangle. Coordinates are in pixels.

### Return type: void

| name | type |
| --- | --- |
| Vector2D_1 | Vector2D |
| Vector2D_2 | Vector2D |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| float_7 | float |
### Example : `function CDebugOverlayScriptHelper:FilledRect2D( Vector2D_1, Vector2D_2, int_3, int_4, int_5, int_6, float_7 ) end`
## CDebugOverlayScriptHelper:HorzArrow()

### Draws a horizontal arrow. Specify endpoints in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:HorzArrow( Vector_1, Vector_2, float_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:Line()

### Draws a line between two points

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:Line( Vector_1, Vector_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:Line2D()

### Draws a line between two points in screenspace

### Return type: void

| name | type |
| --- | --- |
| Vector2D_1 | Vector2D |
| Vector2D_2 | Vector2D |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| float_7 | float |
### Example : `function CDebugOverlayScriptHelper:Line2D( Vector2D_1, Vector2D_2, int_3, int_4, int_5, int_6, float_7 ) end`
## CDebugOverlayScriptHelper:PopDebugOverlayScope()

### Pops the identifier used to group overlays. Overlays marked with this identifier can be deleted in a big batch.

### Return type: void

### Example : `function CDebugOverlayScriptHelper:PopDebugOverlayScope(  ) end`
## CDebugOverlayScriptHelper:PushAndClearDebugOverlayScope()

### Pushes an identifier used to group overlays. Deletes all existing overlays using this overlay id.

### Return type: void

| name | type |
| --- | --- |
| utlstringtoken_1 | utlstringtoken |
### Example : `function CDebugOverlayScriptHelper:PushAndClearDebugOverlayScope( utlstringtoken_1 ) end`
## CDebugOverlayScriptHelper:PushDebugOverlayScope()

### Pushes an identifier used to group overlays. Overlays marked with this identifier can be deleted in a big batch.

### Return type: void

| name | type |
| --- | --- |
| utlstringtoken_1 | utlstringtoken |
### Example : `function CDebugOverlayScriptHelper:PushDebugOverlayScope( utlstringtoken_1 ) end`
## CDebugOverlayScriptHelper:RemoveAllInScope()

### Removes all overlays marked with a specific identifier, regardless of their lifetime.

### Return type: void

| name | type |
| --- | --- |
| utlstringtoken_1 | utlstringtoken |
### Example : `function CDebugOverlayScriptHelper:RemoveAllInScope( utlstringtoken_1 ) end`
## CDebugOverlayScriptHelper:SolidCone()

### Draws a solid cone. Specify endpoint and direction in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| float_4 | float |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:SolidCone( Vector_1, Vector_2, float_3, float_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
## CDebugOverlayScriptHelper:Sphere()

### Draws a wireframe sphere. Specify center in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| int_3 | int |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| bool_7 | bool |
| float_8 | float |
### Example : `function CDebugOverlayScriptHelper:Sphere( Vector_1, float_2, int_3, int_4, int_5, int_6, bool_7, float_8 ) end`
## CDebugOverlayScriptHelper:SweptBox()

### Draws a swept box. Specify endpoints in world space and the bounds in local space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| Vector_3 | Vector |
| Vector_4 | Vector |
| <unknown>_5 | <unknown> |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| int_9 | int |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:SweptBox( Vector_1, Vector_2, Vector_3, Vector_4, <unknown>_5, int_6, int_7, int_8, int_9, float_10 ) end`
## CDebugOverlayScriptHelper:Text()

### Draws 2D text. Specify origin in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| int_2 | int |
| string_3 | string |
| float_4 | float |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:Text( Vector_1, int_2, string_3, float_4, int_5, int_6, int_7, int_8, float_9 ) end`
## CDebugOverlayScriptHelper:Texture()

### Draws a screen-space texture. Coordinates are in pixels.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| Vector2D_2 | Vector2D |
| Vector2D_3 | Vector2D |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| Vector2D_8 | Vector2D |
| Vector2D_9 | Vector2D |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:Texture( string_1, Vector2D_2, Vector2D_3, int_4, int_5, int_6, int_7, Vector2D_8, Vector2D_9, float_10 ) end`
## CDebugOverlayScriptHelper:Triangle()

### Draws a filled triangle. Specify vertices in world space.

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
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:Triangle( Vector_1, Vector_2, Vector_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:VectorText3D()

### Draws 3D text. Specify origin + orientation in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| <unknown>_2 | <unknown> |
| string_3 | string |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:VectorText3D( Vector_1, <unknown>_2, string_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:VertArrow()

### Draws a vertical arrow. Specify endpoints in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| Vector_2 | Vector |
| float_3 | float |
| int_4 | int |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| bool_8 | bool |
| float_9 | float |
### Example : `function CDebugOverlayScriptHelper:VertArrow( Vector_1, Vector_2, float_3, int_4, int_5, int_6, int_7, bool_8, float_9 ) end`
## CDebugOverlayScriptHelper:YawArrow()

### Draws a arrow associated with a specific yaw. Specify endpoints in world space.

### Return type: void

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
| float_3 | float |
| float_4 | float |
| int_5 | int |
| int_6 | int |
| int_7 | int |
| int_8 | int |
| bool_9 | bool |
| float_10 | float |
### Example : `function CDebugOverlayScriptHelper:YawArrow( Vector_1, float_2, float_3, float_4, int_5, int_6, int_7, int_8, bool_9, float_10 ) end`
# CEntities

## CEntities:CreateByClassname()

### Creates an entity by classname

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntities:CreateByClassname( string_1 ) end`
## CEntities:FindAllByClassname()

### Finds all entities by class name. Returns an array containing all the found entities.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntities:FindAllByClassname( string_1 ) end`
## CEntities:FindAllByClassnameWithin()

### Find entities by class name within a radius.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function CEntities:FindAllByClassnameWithin( string_1, Vector_2, float_3 ) end`
## CEntities:FindAllByModel()

### Find entities by model name.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntities:FindAllByModel( string_1 ) end`
## CEntities:FindAllByName()

### Find all entities by name. Returns an array containing all the found entities in it.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntities:FindAllByName( string_1 ) end`
## CEntities:FindAllByNameWithin()

### Find entities by name within a radius.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function CEntities:FindAllByNameWithin( string_1, Vector_2, float_3 ) end`
## CEntities:FindAllByTarget()

### Find entities by targetname.

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntities:FindAllByTarget( string_1 ) end`
## CEntities:FindAllInSphere()

### Find entities within a radius.

### Return type: table

| name | type |
| --- | --- |
| Vector_1 | Vector |
| float_2 | float |
### Example : `function CEntities:FindAllInSphere( Vector_1, float_2 ) end`
## CEntities:FindByClassname()

### Find entities by class name. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
### Example : `function CEntities:FindByClassname( handle_1, string_2 ) end`
## CEntities:FindByClassnameNearest()

### Find entities by class name nearest to a point.

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function CEntities:FindByClassnameNearest( string_1, Vector_2, float_3 ) end`
## CEntities:FindByClassnameWithin()

### Find entities by class name within a radius. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| Vector_3 | Vector |
| float_4 | float |
### Example : `function CEntities:FindByClassnameWithin( handle_1, string_2, Vector_3, float_4 ) end`
## CEntities:FindByModel()

### Find entities by model name. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
### Example : `function CEntities:FindByModel( handle_1, string_2 ) end`
## CEntities:FindByModelWithin()

### Find entities by model name within a radius. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| Vector_3 | Vector |
| float_4 | float |
### Example : `function CEntities:FindByModelWithin( handle_1, string_2, Vector_3, float_4 ) end`
## CEntities:FindByName()

### Find entities by name. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
### Example : `function CEntities:FindByName( handle_1, string_2 ) end`
## CEntities:FindByNameNearest()

### Find entities by name nearest to a point.

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function CEntities:FindByNameNearest( string_1, Vector_2, float_3 ) end`
## CEntities:FindByNameWithin()

### Find entities by name within a radius. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
| Vector_3 | Vector |
| float_4 | float |
### Example : `function CEntities:FindByNameWithin( handle_1, string_2, Vector_3, float_4 ) end`
## CEntities:FindByTarget()

### Find entities by targetname. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| string_2 | string |
### Example : `function CEntities:FindByTarget( handle_1, string_2 ) end`
## CEntities:FindInSphere()

### Find entities within a radius. Pass 'null' to start an iteration, or reference to a previously found entity to continue a search

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
| Vector_2 | Vector |
| float_3 | float |
### Example : `function CEntities:FindInSphere( handle_1, Vector_2, float_3 ) end`
## CEntities:First()

### Begin an iteration over the list of entities

### Return type: handle

### Example : `function CEntities:First(  ) end`
## CEntities:GetLocalPlayerController()

### Get the local player controller.

### Return type: handle

### Example : `function CEntities:GetLocalPlayerController(  ) end`
## CEntities:GetLocalPlayerPawn()

### Get the local player pawn.

### Return type: handle

### Example : `function CEntities:GetLocalPlayerPawn(  ) end`
## CEntities:Next()

### Continue an iteration over the list of entities, providing reference to a previously found entity

### Return type: handle

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function CEntities:Next( handle_1 ) end`
# CEntityInstance

## CEntityInstance:ConnectOutput()

### Adds an I/O connection that will call the named function on this entity when the specified output fires.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function CEntityInstance:ConnectOutput( string_1, string_2 ) end`
## CEntityInstance:Destroy()

### 

### Return type: void

### Example : `function CEntityInstance:Destroy(  ) end`
## CEntityInstance:DisconnectOutput()

### Removes a connected script function from an I/O event on this entity.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function CEntityInstance:DisconnectOutput( string_1, string_2 ) end`
## CEntityInstance:DisconnectRedirectedOutput()

### Removes a connected script function from an I/O event on the passed entity.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| handle_3 | handle |
### Example : `function CEntityInstance:DisconnectRedirectedOutput( string_1, string_2, handle_3 ) end`
## CEntityInstance:FireOutput()

### Fire an entity output

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
| handle_3 | handle |
| table_4 | table |
| float_5 | float |
### Example : `function CEntityInstance:FireOutput( string_1, handle_2, handle_3, table_4, float_5 ) end`
## CEntityInstance:GetClassname()

### 

### Return type: string

### Example : `function CEntityInstance:GetClassname(  ) end`
## CEntityInstance:GetDebugName()

### Get the entity name w/help if not defined (i.e. classname/etc)

### Return type: string

### Example : `function CEntityInstance:GetDebugName(  ) end`
## CEntityInstance:GetEntityHandle()

### Get the entity as an EHANDLE

### Return type: ehandle

### Example : `function CEntityInstance:GetEntityHandle(  ) end`
## CEntityInstance:GetEntityIndex()

### 

### Return type: int

### Example : `function CEntityInstance:GetEntityIndex(  ) end`
## CEntityInstance:GetIntAttr()

### Get Integer Attribute

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CEntityInstance:GetIntAttr( string_1 ) end`
## CEntityInstance:GetName()

### 

### Return type: string

### Example : `function CEntityInstance:GetName(  ) end`
## CEntityInstance:GetOrCreatePrivateScriptScope()

### Retrieve, creating if necessary, the private per-instance script-side data associated with an entity

### Return type: handle

### Example : `function CEntityInstance:GetOrCreatePrivateScriptScope(  ) end`
## CEntityInstance:GetOrCreatePublicScriptScope()

### Retrieve, creating if necessary, the public script-side data associated with an entity

### Return type: handle

### Example : `function CEntityInstance:GetOrCreatePublicScriptScope(  ) end`
## CEntityInstance:GetPrivateScriptScope()

### Retrieve the private per-instance script-side data associated with an entity

### Return type: handle

### Example : `function CEntityInstance:GetPrivateScriptScope(  ) end`
## CEntityInstance:GetPublicScriptScope()

### Retrieve the public script-side data associated with an entity

### Return type: handle

### Example : `function CEntityInstance:GetPublicScriptScope(  ) end`
## CEntityInstance:RedirectOutput()

### Adds an I/O connection that will call the named function on the passed entity when the specified output fires.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| handle_3 | handle |
### Example : `function CEntityInstance:RedirectOutput( string_1, string_2, handle_3 ) end`
## CEntityInstance:RemoveSelf()

### Delete this entity

### Return type: void

### Example : `function CEntityInstance:RemoveSelf(  ) end`
## CEntityInstance:SetIntAttr()

### Set Integer Attribute

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
### Example : `function CEntityInstance:SetIntAttr( string_1, int_2 ) end`
## CEntityInstance:entindex()

### 

### Return type: int

### Example : `function CEntityInstance:entindex(  ) end`
# CEnvEntityMaker

## CEnvEntityMaker:SpawnEntity()

### Create an entity at the location of the maker

### Return type: void

### Example : `function CEnvEntityMaker:SpawnEntity(  ) end`
## CEnvEntityMaker:SpawnEntityAtEntityOrigin()

### Create an entity at the location of a specified entity instance

### Return type: void

| name | type |
| --- | --- |
| hEntity | handle |
### Example : `function CEnvEntityMaker:SpawnEntityAtEntityOrigin( hEntity ) end`
## CEnvEntityMaker:SpawnEntityAtLocation()

### Create an entity at a specified location and orientaton, orientation is Euler angle in degrees (pitch, yaw, roll)

### Return type: void

| name | type |
| --- | --- |
| vecAlternateOrigin | Vector |
| vecAlternateAngles | Vector |
### Example : `function CEnvEntityMaker:SpawnEntityAtLocation( vecAlternateOrigin, vecAlternateAngles ) end`
## CEnvEntityMaker:SpawnEntityAtNamedEntityOrigin()

### Create an entity at the location of a named entity

### Return type: void

| name | type |
| --- | --- |
| pszName | string |
### Example : `function CEnvEntityMaker:SpawnEntityAtNamedEntityOrigin( pszName ) end`
# CEnvProjectedTexture

## CEnvProjectedTexture:SetFarRange()

### Set light maximum range

### Return type: void

| name | type |
| --- | --- |
| flRange | float |
### Example : `function CEnvProjectedTexture:SetFarRange( flRange ) end`
## CEnvProjectedTexture:SetLinearAttenuation()

### Set light linear attenuation value

### Return type: void

| name | type |
| --- | --- |
| flAtten | float |
### Example : `function CEnvProjectedTexture:SetLinearAttenuation( flAtten ) end`
## CEnvProjectedTexture:SetNearRange()

### Set light minimum range

### Return type: void

| name | type |
| --- | --- |
| flRange | float |
### Example : `function CEnvProjectedTexture:SetNearRange( flRange ) end`
## CEnvProjectedTexture:SetQuadraticAttenuation()

### Set light quadratic attenuation value

### Return type: void

| name | type |
| --- | --- |
| flAtten | float |
### Example : `function CEnvProjectedTexture:SetQuadraticAttenuation( flAtten ) end`
## CEnvProjectedTexture:SetVolumetrics()

### Turn on/off light volumetrics: bool bOn, float flIntensity, float flNoise, int nPlanes, float flPlaneOffset

### Return type: void

| name | type |
| --- | --- |
| bOn | bool |
| flIntensity | float |
| flNoise | float |
| nPlanes | int |
| flPlaneOffset | float |
### Example : `function CEnvProjectedTexture:SetVolumetrics( bOn, flIntensity, flNoise, nPlanes, flPlaneOffset ) end`
# CHostage

## CHostage:IsBeingCarried()

### Get whether the hostage is currently being carried or not

### Return type: bool

### Example : `function CHostage:IsBeingCarried(  ) end`
# CInfoData

## CInfoData:QueryColor()

### Query color data for this key

### Return type: Vector

| name | type |
| --- | --- |
| tok | utlstringtoken |
| vDefault | Vector |
### Example : `function CInfoData:QueryColor( tok, vDefault ) end`
## CInfoData:QueryFloat()

### Query float data for this key

### Return type: float

| name | type |
| --- | --- |
| tok | utlstringtoken |
| flDefault | float |
### Example : `function CInfoData:QueryFloat( tok, flDefault ) end`
## CInfoData:QueryInt()

### Query int data for this key

### Return type: int

| name | type |
| --- | --- |
| tok | utlstringtoken |
| nDefault | int |
### Example : `function CInfoData:QueryInt( tok, nDefault ) end`
## CInfoData:QueryNumber()

### Query number data for this key

### Return type: float

| name | type |
| --- | --- |
| tok | utlstringtoken |
| flDefault | float |
### Example : `function CInfoData:QueryNumber( tok, flDefault ) end`
## CInfoData:QueryString()

### Query string data for this key

### Return type: string

| name | type |
| --- | --- |
| tok | utlstringtoken |
| pDefault | string |
### Example : `function CInfoData:QueryString( tok, pDefault ) end`
## CInfoData:QueryVector()

### Query vector data for this key

### Return type: Vector

| name | type |
| --- | --- |
| tok | utlstringtoken |
| vDefault | Vector |
### Example : `function CInfoData:QueryVector( tok, vDefault ) end`
# CInfoWorldLayer

## CInfoWorldLayer:HideWorldLayer()

### Hides this layer

### Return type: void

### Example : `function CInfoWorldLayer:HideWorldLayer(  ) end`
## CInfoWorldLayer:ShowWorldLayer()

### Shows this layer

### Return type: void

### Example : `function CInfoWorldLayer:ShowWorldLayer(  ) end`
# CLogicRelay

## CLogicRelay:Trigger()

### Triggers the logic_relay ]]

### Return type: void

| name | type |
| --- | --- |
| hActivator | handle |
| hCaller | handle |
### Example : `function CLogicRelay:Trigger( hActivator, hCaller ) end`
# CMarkupVolumeTagged

## CMarkupVolumeTagged:HasTag()

### Does this volume have the given tag.

### Return type: bool

| name | type |
| --- | --- |
| pszTagName | string |
### Example : `function CMarkupVolumeTagged:HasTag( pszTagName ) end`
# CNativeOutputs

## CNativeOutputs:AddOutput()

### Add an output

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function CNativeOutputs:AddOutput( string_1, string_2 ) end`
## CNativeOutputs:Init()

### Initialize with number of outputs

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CNativeOutputs:Init( int_1 ) end`
# CPhysicsProp

## CPhysicsProp:DisableMotion()

### Disable motion for the prop

### Return type: void

### Example : `function CPhysicsProp:DisableMotion(  ) end`
## CPhysicsProp:EnableMotion()

### Enable motion for the prop

### Return type: void

### Example : `function CPhysicsProp:EnableMotion(  ) end`
## CPhysicsProp:SetDynamicVsDynamicContinuous()

### Enable/disable dynamic vs dynamic continuous collision traces

### Return type: void

| name | type |
| --- | --- |
| bIsDynamicVsDynamicContinuousEnabled | bool |
### Example : `function CPhysicsProp:SetDynamicVsDynamicContinuous( bIsDynamicVsDynamicContinuousEnabled ) end`
# CPointClientUIWorldPanel

## CPointClientUIWorldPanel:AcceptUserInput()

### Tells the panel to accept user input.

### Return type: void

### Example : `function CPointClientUIWorldPanel:AcceptUserInput(  ) end`
## CPointClientUIWorldPanel:AddCSSClasses()

### Adds CSS class(es) to the panel

### Return type: void

| name | type |
| --- | --- |
| pszClasses | string |
### Example : `function CPointClientUIWorldPanel:AddCSSClasses( pszClasses ) end`
## CPointClientUIWorldPanel:IgnoreUserInput()

### Tells the panel to ignore user input.

### Return type: void

### Example : `function CPointClientUIWorldPanel:IgnoreUserInput(  ) end`
## CPointClientUIWorldPanel:IsGrabbable()

### Returns whether this entity is grabbable.

### Return type: bool

### Example : `function CPointClientUIWorldPanel:IsGrabbable(  ) end`
## CPointClientUIWorldPanel:RemoveCSSClasses()

### Remove CSS class(es) from the panel

### Return type: void

| name | type |
| --- | --- |
| pszClasses | string |
### Example : `function CPointClientUIWorldPanel:RemoveCSSClasses( pszClasses ) end`
# CPointTemplate

## CPointTemplate:DeleteCreatedSpawnGroups()

### Deletes any spawn groups that this point_template has spawned. Note: The point_template will not be deleted by this. ]]

### Return type: void

### Example : `function CPointTemplate:DeleteCreatedSpawnGroups(  ) end`
## CPointTemplate:ForceSpawn()

### Spawns all of the entities the point_template is pointing at. ]]

### Return type: void

### Example : `function CPointTemplate:ForceSpawn(  ) end`
## CPointTemplate:GetSpawnedEntities()

### Get the list of the most recent spawned entities ]]

### Return type: handle

### Example : `function CPointTemplate:GetSpawnedEntities(  ) end`
## CPointTemplate:SetSpawnCallback()

### Set a callback for when the template spawns entities. The spawned entities will be passed in as an array. ]]

### Return type: void

| name | type |
| --- | --- |
| hCallbackFunc | handle |
| hCallbackScope | handle |
### Example : `function CPointTemplate:SetSpawnCallback( hCallbackFunc, hCallbackScope ) end`
# CPointWorldText

## CPointWorldText:SetMessage()

### Set the message on this entity.

### Return type: void

| name | type |
| --- | --- |
| pMessage | string |
### Example : `function CPointWorldText:SetMessage( pMessage ) end`
# CSceneEntity

## CSceneEntity:AddBroadcastTeamTarget()

### Adds a team (by index) to the broadcast list

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CSceneEntity:AddBroadcastTeamTarget( int_1 ) end`
## CSceneEntity:Cancel()

### Cancel scene playback

### Return type: void

### Example : `function CSceneEntity:Cancel(  ) end`
## CSceneEntity:EstimateLength()

### Returns length of this scene in seconds.

### Return type: float

### Example : `function CSceneEntity:EstimateLength(  ) end`
## CSceneEntity:FindCamera()

### Get the camera

### Return type: handle

### Example : `function CSceneEntity:FindCamera(  ) end`
## CSceneEntity:FindNamedEntity()

### given an entity reference, such as !target, get actual entity from scene object

### Return type: handle

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CSceneEntity:FindNamedEntity( string_1 ) end`
## CSceneEntity:IsPaused()

### If this scene is currently paused.

### Return type: bool

### Example : `function CSceneEntity:IsPaused(  ) end`
## CSceneEntity:IsPlayingBack()

### If this scene is currently playing.

### Return type: bool

### Example : `function CSceneEntity:IsPlayingBack(  ) end`
## CSceneEntity:LoadSceneFromString()

### given a dummy scene name and a vcd string, load the scene

### Return type: bool

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function CSceneEntity:LoadSceneFromString( string_1, string_2 ) end`
## CSceneEntity:RemoveBroadcastTeamTarget()

### Removes a team (by index) from the broadcast list

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CSceneEntity:RemoveBroadcastTeamTarget( int_1 ) end`
## CSceneEntity:Start()

### Start scene playback, takes activatorEntity as param

### Return type: void

| name | type |
| --- | --- |
| handle_1 | handle |
### Example : `function CSceneEntity:Start( handle_1 ) end`
# CScriptKeyValues

## CScriptKeyValues:GetValue()

### Reads a spawn key

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CScriptKeyValues:GetValue( string_1 ) end`
# CScriptParticleManager

## CScriptParticleManager:CreateParticle()

### Creates a new particle effect

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
| handle_3 | handle |
### Example : `function CScriptParticleManager:CreateParticle( string_1, int_2, handle_3 ) end`
## CScriptParticleManager:CreateParticleForPlayer()

### Creates a new particle effect that only plays for the specified player

### Return type: int

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
| handle_3 | handle |
| handle_4 | handle |
### Example : `function CScriptParticleManager:CreateParticleForPlayer( string_1, int_2, handle_3, handle_4 ) end`
## CScriptParticleManager:DestroyParticle()

### (int index, bool bDestroyImmediately) - Destroy a particle, if bDestroyImmediately destroy it without playing end caps.

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| bool_2 | bool |
### Example : `function CScriptParticleManager:DestroyParticle( int_1, bool_2 ) end`
## CScriptParticleManager:GetParticleReplacement()

### 

### Return type: string

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
### Example : `function CScriptParticleManager:GetParticleReplacement( string_1, handle_2 ) end`
## CScriptParticleManager:ReleaseParticleIndex()

### Frees the specified particle index

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CScriptParticleManager:ReleaseParticleIndex( int_1 ) end`
## CScriptParticleManager:SetParticleAlwaysSimulate()

### 

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
### Example : `function CScriptParticleManager:SetParticleAlwaysSimulate( int_1 ) end`
## CScriptParticleManager:SetParticleControl()

### Set the control point data for a control on a particle effect

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
| Vector_3 | Vector |
### Example : `function CScriptParticleManager:SetParticleControl( int_1, int_2, Vector_3 ) end`
## CScriptParticleManager:SetParticleControlEnt()

### 

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
| handle_3 | handle |
| int_4 | int |
| string_5 | string |
| Vector_6 | Vector |
| bool_7 | bool |
### Example : `function CScriptParticleManager:SetParticleControlEnt( int_1, int_2, handle_3, int_4, string_5, Vector_6, bool_7 ) end`
## CScriptParticleManager:SetParticleControlOffset()

### (int iIndex, int iPoint, Vector vecOffset ) - Set the linear offset for a control on a particle effect

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
| Vector_3 | Vector |
### Example : `function CScriptParticleManager:SetParticleControlOffset( int_1, int_2, Vector_3 ) end`
## CScriptParticleManager:SetParticleControlTransform()

### (int iIndex, int iPoint, Vector vOrigin, QAngle qAngles ) - Set the transform for a control on a particle effect

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
| Vector_3 | Vector |
| QAngle_4 | QAngle |
### Example : `function CScriptParticleManager:SetParticleControlTransform( int_1, int_2, Vector_3, QAngle_4 ) end`
## CScriptParticleManager:SetParticleControlTransformForward()

### (int iIndex, int iPoint, Vector vOrigin, Vector vecForward ) - Set the origin and forward direction for a control on a particle effect

### Return type: void

| name | type |
| --- | --- |
| int_1 | int |
| int_2 | int |
| Vector_3 | Vector |
| Vector_4 | Vector |
### Example : `function CScriptParticleManager:SetParticleControlTransformForward( int_1, int_2, Vector_3, Vector_4 ) end`
# CScriptPrecacheContext

## CScriptPrecacheContext:AddResource()

### Precaches a specific resource

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CScriptPrecacheContext:AddResource( string_1 ) end`
## CScriptPrecacheContext:GetValue()

### Reads a spawn key

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function CScriptPrecacheContext:GetValue( string_1 ) end`
# Convars

## Convars:GetBool()

### returns the convar as a boolean flag. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Convars:GetBool( string_1 ) end`
## Convars:GetCommandClient()

### returns the player who issued this console command. ]]

### Return type: handle

### Example : `function Convars:GetCommandClient(  ) end`
## Convars:GetFloat()

### returns the convar as a float. May return null if no such convar. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Convars:GetFloat( string_1 ) end`
## Convars:GetInt()

### returns the convar as an int. May return null if no such convar. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Convars:GetInt( string_1 ) end`
## Convars:GetStr()

### returns the convar as a string. May return null if no such convar. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function Convars:GetStr( string_1 ) end`
## Convars:RegisterCommand()

### register a console command. ]]

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| handle_2 | handle |
| string_3 | string |
| int_4 | int |
### Example : `function Convars:RegisterCommand( string_1, handle_2, string_3, int_4 ) end`
## Convars:RegisterConvar()

### RegisterConvar(name, defaultValue, helpString, flags): register a new console variable.

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
| string_3 | string |
| int_4 | int |
### Example : `function Convars:RegisterConvar( string_1, string_2, string_3, int_4 ) end`
## Convars:SetBool()

### sets the value of the convar to the bool. ]]

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| bool_2 | bool |
### Example : `function Convars:SetBool( string_1, bool_2 ) end`
## Convars:SetFloat()

### sets the value of the convar to the float. ]]

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| float_2 | float |
### Example : `function Convars:SetFloat( string_1, float_2 ) end`
## Convars:SetInt()

### sets the value of the convar to the int. ]]

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
### Example : `function Convars:SetInt( string_1, int_2 ) end`
## Convars:SetStr()

### sets the value of the convar to the string. ]]

### Return type: void

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function Convars:SetStr( string_1, string_2 ) end`
# GlobalSys

## GlobalSys:CommandLineCheck()

### returns true if the command line param was used, otherwise false. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
### Example : `function GlobalSys:CommandLineCheck( string_1 ) end`
## GlobalSys:CommandLineFloat()

### returns the command line param as a float. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
| float_2 | float |
### Example : `function GlobalSys:CommandLineFloat( string_1, float_2 ) end`
## GlobalSys:CommandLineInt()

### returns the command line param as an int. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
| int_2 | int |
### Example : `function GlobalSys:CommandLineInt( string_1, int_2 ) end`
## GlobalSys:CommandLineStr()

### returns the command line param as a string. ]]

### Return type: table

| name | type |
| --- | --- |
| string_1 | string |
| string_2 | string |
### Example : `function GlobalSys:CommandLineStr( string_1, string_2 ) end`
# SteamInfo

## SteamInfo:IsPublicUniverse()

### Is the script connected to the public Steam universe

### Return type: bool

### Example : `function SteamInfo:IsPublicUniverse(  ) end`
