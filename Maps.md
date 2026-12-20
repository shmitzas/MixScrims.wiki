# Maps

`maps.jsonc` (in `addons/swiftlys2/configs/plugins/MixScrims/`) is the map pool: the maps the vote offers, and the only maps `!map` loads.

- Changes apply on save.
- The list in the file replaces the built-in one whole. Comment an entry out with `//` to take it out of rotation.
- An entry with neither `Name` nor `Id` cannot load, and the console logs an error naming the file.
- Each entry's shown name — its `Name`, or its `Id` when it has none — must differ from every other entry's, ignoring case. Of two that match, a vote for either counts for the first, and the console warns, naming both.

---

## Default file

```jsonc
{
  "MapsConfig": {
    "Maps": [
      {
        "Name": "Mirage",
        "Id": "de_mirage"
      },
      {
        "Name": "Dust2",
        "Id": "de_dust2"
      },
      {
        "Name": "Inferno",
        "Id": "de_inferno"
      },
      {
        "Name": "Anubis",
        "Id": "de_anubis"
      },
      {
        "Name": "Overpass",
        "Id": "de_overpass"
      },
      {
        "Name": "Ancient",
        "Id": "de_ancient"
      },
      {
        "Name": "Ancient Night",
        "Id": "de_ancient_night"
      },
      {
        "Name": "Nuke",
        "Id": "de_nuke"
      },
      {
        "Name": "Vertigo",
        "Id": "de_vertigo"
      }
    ]
  }
}
```

---

## Map entries

| Field | Default | Description |
|-------|---------|-------------|
| `Name` | — | Shown in the vote menu and in chat. Without it, the `Id` is shown instead. Give each map its own |
| `Id` | `Name` | An official map such as `de_mirage`, or a Workshop item ID such as `3070596702` or `ws:3070596702` |

An `Id` of digits, with or without `ws:`, loads from the Workshop; anything else loads with `changelevel`.

```jsonc
{
  "MapsConfig": {
    "Maps": [
      {
        "Name": "Mirage",
        "Id": "de_mirage"
      },
      // {
      //   "Name": "Vertigo",
      //   "Id": "de_vertigo"
      // },
      {
        "Name": "Cache",
        "Id": "3070596702"
      }
    ]
  }
}
```

A pool of Mirage and the Workshop's Cache, with Vertigo out of rotation.

---

## Map vote

The vote offers every map in the pool, in random order, except the ones played recently:

- `DisallowVotePreviousMaps` (in [`config.jsonc`](Configuration#phases)) is how many recent maps it leaves out. `0` still leaves out the last one.
- A map counts as played once a match starts on it. The list survives resets, but not a restart.
- A vote started by `!rtv` also leaves out the current map, unless it is the only one left.

The map with the most votes wins. With no votes, a random map other than the current one wins. Players change their vote with `!revote`.

If no map is left to offer, the vote fails with **No maps found!** — [Troubleshooting](Troubleshooting#match-flow).

---

## Admin commands

Permission: `managemix`.

| Command | Description |
|---------|-------------|
| `!map <map>` | Load a map from the pool, by `Name` or `Id`, in 5 s |
| `!maps` | List the maps the next vote offers |
| `!maplist_all` | List the whole pool |

`!map` keeps the current phase. To start over on the new map, `!mix_reset` first.
