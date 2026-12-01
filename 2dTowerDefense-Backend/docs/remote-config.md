# Remote Config (balance tuning)

Lets tower and zombie numbers be changed from the Firebase console without an app update.

## Parameter
- Name: `balance_json`
- Type: JSON (or String)
- Example: `firebase/remote-config-example.json`

```json
{
  "towers":  { "gunner": { "cost": 150, "damage": 1, "range": 75, "fireInterval": 0.25 } },
  "zombies": { "normal": { "health": 3, "speed": 1.0 } }
}
```

Tower names: soldier, gunner, sniper, grenadier, flamethrower, tesla, trapper, ice.
Zombie names: normal, runner, brute, megaBoss.
Anything left out keeps the value built into the app.

## Allowed ranges
| Field | Allowed |
|---|---|
| `cost` | whole number, 1 to 5000 |
| `damage` | whole number, 0 to 1000 |
| `range` | 10 to 4000 |
| `fireInterval` (seconds) | 0.05 to 30 |
| `health` | whole number, 1 to 100000 |
| `speed` (1.0 = normal) | 0.05 to 5 |

A value outside its range, not a number, or an unknown field is ignored on its own; the built-in default is used for it. If the whole JSON is invalid, every default is used.

## How the app uses it
- The app starts with the built-in defaults, so it works offline and on first launch.
- At launch it applies the last fetched values, then fetches fresh ones. Debug builds fetch every launch; release builds at most once an hour.
- Code: `Core/RemoteBalance.swift` in the front end repo.

## How to test
1. Firebase console > Remote Config > add `balance_json` and Publish changes.
2. Relaunch the app. The Xcode console prints `RemoteBalance: remote: N value(s) applied, M rejected`.
3. Set `{"towers":{"gunner":{"cost":999}}}`: the Gunner costs $999.
4. Go offline and relaunch: the value is kept.
5. Set `{"towers":{"gunner":{"cost":-5}}}`: it is rejected and the Gunner returns to its default price.
