## 🎮 Match Flow

The plugin manages matches through distinct states:

```
┌─────────────────────────────────────────────────────────────┐
│                        1. WARMUP                            │
│  • Players join and ready up using !ready                   │
│  • Minimum 10 players required (configurable)               │
│  • Server announces ready status periodically               │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     2. MAP VOTING                           │
│  • All ready players vote for a map                         │
│  • 30 second voting window (configurable)                   │
│  • Players can revote using !revote                         │
│  • Map with most votes wins                                 │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   3. CAPTAIN SELECTION                      │
│  • Two captains randomly selected (CT & T)                  │
│  • Admins can manually set captains with !captain           │
│  • Team names set to captain names                          │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    4. TEAM PICKING                          │
│  • Captains alternate picking players                       │
│  • Random captain starts first                              │
│  • Players moved to spectator until picked                  │
│  • Continues until all players assigned                     │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     5. KNIFE ROUND                          │
│  • Knife-only warmup round                                  │
│  • Winning team captain chooses starting side               │
│  • Options: !stay or !switch                                │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                       6. MATCH                              │
│  • Competitive match begins                                 │
│  • Team timeouts available (!timeout)                       │
│  • Standard CS2 competitive rules                           │
│  • Match ends naturally or via admin commands               │
└─────────────────────────────────────────────────────────────┘
```