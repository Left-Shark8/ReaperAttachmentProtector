# ReaperAttachmentProtector

RocketMod plugin for Unturned.

## What It Does

- Disables attachment wear on loaded barrel assets and magazine attachment assets.
- Prevents protected attachment assets from being deleted at zero quality where supported by the game asset field.
- Periodically repairs protected attachment items in online player inventories back to the configured target quality.

Protected attachment types are configurable:

- Barrels
- Sights
- Grips
- Tacticals
- Magazines

## Commands

None.

## Install

Drag the included `Plugins` folder into the server's `Rocket` folder.

```text
Rocket/
  Plugins/
    ReaperAttachmentProtector.dll
    ReaperAttachmentProtector/
      ReaperAttachmentProtector.configuration.xml
      ReaperAttachmentProtector.en.translation.xml
```

No extra `Libraries` DLLs are required beyond normal Rocket/Unturned server libraries.

## Current Server Config

- Disable attachment wear on load: true
- Repair attachment items in inventories: true
- Repair interval: 3 seconds
- Target quality: 100
- Includes barrels, sights, grips, tacticals, and magazines.
