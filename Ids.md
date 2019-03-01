Every Resource has an unique identifier made out of a `serverId` and `resourceId` part.

### ServerId
Is a 64 bit Integer wich is split up into 3 parts.
 * `0-23` Region Id: Unique number assigned on a country/states level
 * `24-47` Location Id: Incrementing number assigned 'per building'
 * `48-63` Local ServerId: Incrementing number assinged inside a building
Format: [RegionId][LocationId][LocalServerId]
Example (hex) 000001-000001-0001 (dash - is usually not there)

### ResourceId
Is a 64 bit Integer wich is split up into 2 parts:
 * last 7 digits are incrementing per second (10 Million)
 * First digits represent the second count since 1.1.2000 0:0
Format: [Seconds][IncrementingNumber]
Example (dec) 123456-0000001 (dash - is usually not there)
This is calculated via the `c#` `DateTime.Ticks`.




