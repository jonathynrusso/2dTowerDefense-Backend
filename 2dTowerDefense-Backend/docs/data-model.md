# Data model

## Cloud saves (Cloud Firestore)
Signed-in players can continue a run on another device. Guests are saved on the device only.

Path: `playerSaves/{uid}/maps/{mapID}/devices/{deviceID}`

| Field | Type | Notes |
|---|---|---|
| `payload` | bytes | The run checkpoint, JSON-encoded |
| `savedAt` | timestamp | When this device last saved |

Each device writes only its own `deviceID` document. A device reads the other devices' documents to offer "continue on this device". The checkpoint fields (wave, money, health, towers and so on) are listed in the schema repo, `schemas/player-profile.md`. The game validates a downloaded checkpoint and ignores one with out-of-range values.

## Not stored in the cloud
- Global upgrades and scrap (kept on the device, per account or guest).
- Settings (sound and music).
