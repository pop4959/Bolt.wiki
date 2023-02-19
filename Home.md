# Documentation
Until Bolt is developed enough to write a cohesive wiki, this will serve as general documentation for features currently present in the latest development builds of Bolt. Check back often as this page is likely to be updated somewhat frequently.

## Why Bolt?

TODO

## Migration for LWC users

Bolt includes conversions between the database formats of Bolt and LWC. If you are currently using LWC, it is incredibly easy to switch to Bolt, and likewise, switch back to LWC if things aren't working correctly.

Please note that this currently only supports SQLite (if you don't know what this means, you are fine).

The conversion should be safe, but be responsible and make a backup of your database(s) before continuing in case anything happens.

### LWC -> Bolt

1. Ensure both plugins are installed
2. Use the command `/bolt convert` to convert your LWC data to Bolt
3. Uninstall LWC and restart the server
4. Do not delete your lwc.db file, as it will still be useful if you decide to switch back

### Bolt -> LWC

**Important**: Please let us know by [making an issue](https://github.com/pop4959/Bolt/issues) or posting on the Bolt Discord if you are temporarily uninstalling due to a problem or missing feature. It is a goal to fix any issues preventing you from fully switching to Bolt.

1. Ensure both plugins are installed
2. Use the command `/bolt convert back` to convert your Bolt data back to LWC
3. Uninstall Bolt and restart the server



## Features

TODO

## Commands

TODO

## Permissions

TODO

## Configuration

TODO

## FAQ

This section will be updated with questions that people have about LWC and Bolt.