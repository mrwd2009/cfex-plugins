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

This repository distributes plugin files, not the CFEX server. The server remains hosted at https://apps.cfexcloud.com/api/m2m/mcp. Each customer authorizes their own CFEX account.

Publishing the local marketplace does not change the separately saved private plugin. Keep both releases synchronized if maintaining both distribution routes.

CFEX Platform 0.1.4: organization and tenant selection

OAuth consent grants account permissions and no longer asks the user to choose an
organization or tenant. The plugin's cfex-workflow skill first calls
get_available_organizations_and_tenants, uses the returned preferred pair when no
context is specified, and honors explicit user choices. Partial selections with
multiple matches require clarification. File Center (cfex_file_center) and Partner
Center (cfex_partner_center) are excluded from discovery.

whoami, get_default_organization_ids, and get_hourly_usage now require explicit
organizationCode and tenantCode parameters. whoami also returns roleDisplayName.
Switching context does not require reconnecting; the reauthorize tool was removed.
Membership and role checks apply to the selected organization and tenant. Viewer
can read; write tools, when available, additionally require MCP write permission
and a recognized higher role in that tenant.

The portable plugin discovers skills/ automatically. The Codex compatibility
manifest explicitly references ./skills/. Both manifests use version 0.1.4.
This package requires the corresponding updated MCP server. Updating these local
files does not deploy the backend, publish the marketplace, or update an installed
plugin. After publishing through your normal release process, refresh the
marketplace, update/reinstall the plugin if prompted, and start a new chat.
