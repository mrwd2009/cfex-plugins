CFEX plugin marketplace

Publisher setup
1. Create a Git repository for these files. Include the hidden .agents and plugin compatibility files.
2. Push the repository to a Git host customers can access.
3. Replace mrwd2009/cfex-plugins below with the real repository URL.

Customer setup
codex plugin marketplace add https://github.com/mrwd2009/cfex-plugins.git
Restart the desktop app, open Plugins, select CFEX Plugins, install CFEX Platform, and complete CFEX OAuth sign-in. Start a new chat and select the plugin with @.

Refresh the marketplace
codex plugin marketplace upgrade cfex-plugins
Use the desktop app to update/reinstall the plugin if prompted, and start a new chat.

This repository distributes plugin files, not the CFEX server. The server remains hosted at https://apps-infra.cfexcloud.com/api/m2m/mcp. Each customer authorizes their own CFEX account.

Publishing the local marketplace does not change the separately saved private plugin. Keep both releases synchronized if maintaining both distribution routes.
