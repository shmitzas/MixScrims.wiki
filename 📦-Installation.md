### Prerequisites

- Counter-Strike 2 Dedicated Server
- [SwiftlyS2](https://github.com/swiftly/swiftly) plugin framework installed
- .NET 10 Runtime

### Steps

1. **Download Latest Release**
   ```bash
   # Download from releases page or build from source
   ```

2. **Extract Plugin**
   ```
   # Extract to your Swiftly plugins directory
   └── csgo/
       └── addons/
           └── swiftly/
               └── plugins/
                   └── MixScrims/
   ```

3. **Configure Plugin**
   - Start server to generate `config.jsonc`
   - Edit configuration file with your settings
   - Add Discord webhook URLs
   - Configure map pool

4. **Add Server Configs**
   - Place CS2 config files in `csgo/cfg/` directory
   - Required configs:
     - `mixscrims/warmup.cfg`
     - `mixscrims/teampick.cfg`
     - `mixscrims/knife_round.cfg`
     - `mixscrims/match_start.cfg`
     - `mixscrims/staging_overrides.cfg` (if using TestMode)
     - `mixscrims/production_overrides.cfg`

5. **Set Permissions**
   ```
   # Grant managemix permission to admins
   # (Refer to Swiftly documentation for permission management)
   ```

6. **Restart Server**
