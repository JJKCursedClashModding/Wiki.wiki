
<details>
<summary>Introduction to Data Table Modding</summary>

## Introduction to Data Table Modding

Data Tables are pretty much like spreadsheets or database tables.

Example:
| Attack | Damage | Knockback | Animation |
|----|----|----|----|
| Attack A| 20 | Large | Attack_A |
| Attack B| 100 | Spin | Attack_B |
| Attack C| 0 | Small | Attack_C_1 |

This isn't a real table, just an example.

The files we edit are slightly different, they are in JSON form. The above table would look like this:
```json
{
  "Attack A": {
    "Damage": 20,
    "Knockback": 2, (This will be covered later, but for now, 2 = Large)
    "Animation_Id": "Attack_A"
  },
  "Attack B": {
    "Damage": 100,
    "Knockback": 1,
    "Animation_Id": "Attack_B"
  },
  "Attack A": {
    "Damage": 0,
    "Knockback": 3,
    "Animation_Id": "Attack_C_1"
  }
}
```

There's three kinds of fields in Data Tables:
- **Values:** These are just values. Can either be numbers (like damage above) or text (eg. `"Name": "NAME VALUE"`)
- **IDs:** These usually have Id_ or _Id in the name. `Animation_Id` is an example of an ID. These point to rows in another table.
- **Enums:** These are a bit more complicated. These fields have a limited amount of options, and each number is represented by a number. For example, for `"ArcadeDifficulty"`, the enum looks like this:
```ts
enum EGameArcadeDifficulty {
  None = 0,
  Easy = 1,
  Normal = 2,
  Hard = 3,
  Invalid = 255,
  EGameArcadeDifficulty_MAX = 256,
}
```
You can ignore the `MAX` option. Each of the values is represented by a number. So if I wanted to set `ArcadeDifficulty` to Normal, I would put this in the json:
```json
  "ArcadeDifficulty": 2
```

You can see all the enums here: https://github.com/JJKCursedClashModding/DataTables/blob/master/wiki/enums.ts

We'll try to add what each table does, and field explanations and types for each field in a reference somewhere.
</details>

<details>
<summary>Introduction to Mod Kit Modding</summary>

## Introduction to Mod Kit Modding
</details>

<details>
<summary>Editing an Attack's Properties</summary>

## Editing an Attack's Properties
</details>

<details>
<summary>Porting Attacks to Other Characters</summary>

## Porting Attacks to Other Characters
</details>

<details>
<summary>Making an NPC Playable</summary>

## Making an NPC Playable
</details>

<details>
<summary>Creating a new Character Blueprint (for new costumes/characters)</summary>

## Creating a new Character Blueprint (for new costumes/characters)
</details>

<details>
<summary>Replacing Existing Blueprints (to override behaviour)</summary>

## Replacing Existing Blueprints (to override behaviour)
</details>

<details>
<summary>Creating Logic Mods</summary>

## Creating Logic Mods
</details>

<details>
<summary>Creating Mod Manager Mods</summary>

## Creating Mod Manager Mods
</details>