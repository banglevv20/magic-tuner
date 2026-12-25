<h1 align="center">Magic Tuner</h1>

  ![magictuner](https://github.com/user-attachments/assets/1cc27f23-6f84-449c-99a6-afe218144339)

## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Google_Play_Store_badge_EN.svg/120px-Google_Play_Store_badge_EN.svg.png" width="60"> [Download Magic Tuner](https://play.google.com/store/apps/details?id=com.levv.gametuner&pcampaignid=web_share)

## Magic Tuner Updates
This repository contains update metadata and resources for **Magic Tuner**.  
It is used by the application to check the latest version and fetch update notes.

### Purpose
- Hosts update metadata  
- Stores version information for the in-app update checker  
- Provides public access to lightweight update resources  
- Keeps a clean changelog for each release  

### Notes
- This repository does **not** include the Magic Tuner application source code  
- Only update-related data is stored here


## Game API
Game API in Magic Tuner enables the system-level Game Manager available on Android 10 and newer devices.  
When supported by the device, Game Manager can be activated to apply per-game performance profiles without affecting other apps.

Magic Tuner extends this capability by allowing custom control over:
- Rendering behavior  
- Target FPS  
- Downscaling level  

All changes are applied per game and do not modify global system settings.  
This approach ensures that users can freely adjust performance preferences without risk, without system instability, and without affecting non-gaming apps.


## Magic Addon

Magic Addon is a modular extension system that allows users and developers to customize Android behavior through scripts and interactive interfaces.

### Supported Features

- Install, reinstall, enable, disable, refresh, and uninstall Magic Addons
- Automatic execution of customization scripts
- Custom module icons and backgrounds
- Built-in version update checker
- Integrated WebUI support
- Magisk module management

### Addon Structure

A Magic Addon is distributed as a `.zip` package with the following structure:

```text
Addon.zip
├── info.sh
├── install.sh
├── customize/
├── uninstall/
│   └── uninstall.sh
└── webroot/
    ├── index.html
    ├── style.css
    ├── script.js
    └── actions/
```

- `info.sh` — Required addon metadata
- `install.sh` — Required installation script
- `customize/` — Optional customization scripts
- `uninstall/` — Optional removal and cleanup scripts
- `webroot/` — Optional interactive WebUI

### WebUI Support

Magic Tuner includes a built-in WebUI interface that allows developers to create interactive controls using HTML, CSS, and JavaScript.

- Native WebUI integration for Magic Addons
- WebUI support for installed Magisk modules
- Compatibility with selected KernelSU and APatch WebUI APIs
- Local HTML, CSS, and JavaScript resources
- Interactive controls and script execution
- Root or Shizuku access for Magic Addons
- Root access required for Magisk modules

WebUI assets must be placed inside the `webroot/` directory, with `index.html` as the main entry point.

### Magisk Module Support

Magic Tuner allows rooted users to manage installed Magisk modules directly from the Magic Addon interface.

- View installed modules and their status
- Enable or disable modules
- Mark modules for removal
- Open supported module WebUI interfaces

Some module changes may require a device reboot.

### Auto-Run Behavior
Magic Tuner automatically executes customization scripts from enabled addons once per device boot when the application is opened and the required access is available.
Disabled addons are skipped, and incomplete executions can be retried later.

### Security and Permissions
Magic Tuner uses the existing Root or Shizuku authorization to execute addon operations. External WebUI resources and navigation are restricted.
Only install addons and modules from trusted developers.


## Credits
- **Magic Tuner Lead Developer** – [Levv](https://www.youtube.com/c/BANGLEvV)  
- **Core Contributor** – [User Sabun](https://www.youtube.com/channel/UCHepqylvjYSUcoxwu75uCmg/join)  
- **Android API Documentation** – [Android Developers](https://developer.android.com)  
- **Root Environment Provider** – [Magisk (topjohnwu)](https://github.com/topjohnwu/Magisk)  
- **Shizuku Service Provider** – [RikkaApps / Shizuku](https://shizuku.rikka.app/)  
- **WebUI API Reference** – [KernelSU (tiann)](https://github.com/tiann/KernelSU)
- **WebUI Compatibility Reference** – [APatch (bmax121)](https://github.com/bmax121/APatch)

## License
Magic Tuner is proprietary software.  
All rights reserved © 2023 Levv.

Redistribution, modification, reverse engineering, or commercial use of this software — including its modules, scripts, assets, logic, or runtime components — is strictly prohibited without explicit written permission.

## Third-Party Attribution
- **Android API documentation ©** – [Google](https://developer.android.com)  
- **Magisk root environment ©** – [topjohnwu](https://github.com/topjohnwu/Magisk)  
- **Shizuku service ©** – [RikkaApps](https://shizuku.rikka.app/)
- **KernelSU WebUI API ©** – [KernelSU Contributors](https://github.com/tiann/KernelSU)
- **APatch WebUI ©** – [APatch Contributors](https://github.com/bmax121/APatch)

**Note:** This project is closed-source. Documentation only.
