# Installation

This guide covers all methods for installing the MoodleConnect plugin on your Moodle site.

## Requirements

- **Moodle**: 4.0 or higher
- **PHP**: 7.4 or higher
- **HTTPS**: Required for secure communication

## Method 1: Moodle Plugin Installer (Recommended)

The easiest way to install the plugin:

1. Download the latest release ZIP from:
   - [GitHub Releases](https://github.com/kcanakdag/moodle-local_mc_plugin/releases)

2. Log in to your Moodle site as an administrator

3. Navigate to **Site administration → Plugins → Install plugins**

4. Upload the ZIP file and click **Install plugin from the ZIP file**

5. Follow the on-screen instructions to complete the installation

## Method 2: Manual Installation

1. Download and extract the latest release ZIP

2. Upload the `mc_plugin` folder to your Moodle's `local/` directory:
   ```
   /path/to/moodle/local/mc_plugin/
   ```

3. Ensure the folder structure looks like:
   ```
   local/
   └── mc_plugin/
       ├── classes/
       ├── db/
       ├── lang/
       ├── version.php
       └── ...
   ```

4. Log in as administrator and navigate to **Site administration → Notifications**

5. Moodle will detect the new plugin and prompt you to upgrade

## Method 3: Git Clone (For Developers)

```bash
cd /path/to/moodle/local
git clone https://github.com/kcanakdag/moodle-local_mc_plugin.git mc_plugin
```

Then visit **Site administration → Notifications** to complete the installation.

## Verifying Installation

After installation, verify the plugin is working:
1. Go to **Site administration → Plugins → Local plugins**
2. You should see "MoodleConnect" in the list
3. Click on it to access the settings page

## Upgrading

To upgrade to a newer version:
1. Download the new version
2. Replace the `local/mc_plugin` folder with the new files
3. Visit **Site administration → Notifications**
4. Moodle will run any necessary database upgrades

> **Important:** Plugin version **5.2.0** or higher is recommended for full functionality including reverse sync, action limit management, and Moodle Actions.

## Uninstalling

1. Go to **Site administration → Plugins → Plugins overview**
2. Find "MoodleConnect" and click **Uninstall**
3. Confirm the uninstallation

> **Note:** Uninstalling removes all plugin settings. Your data in MoodleConnect service remains intact.

## Next Steps

Once installed, proceed to [Configuration](Configuration) to connect your site.
