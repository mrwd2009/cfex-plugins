---
name: cfex-workflow
description: Use when working with the CFEX MCP tools to discover organizations and tenants, inspect the current user's profile and role, resolve default marketplace IDs, or analyze hourly meter usage.
---

# CFEX context and meter usage

Use the connected CFEX MCP server and its currently advertised tool schemas. OAuth
consent selects account permissions; organization and tenant selection happens in
conversation and is passed explicitly to each contextual tool.

## Choose an organization and tenant

1. Call `get_available_organizations_and_tenants` before selecting a context. It
   returns `joinedTenantList` and `preferredOrgTenant`, with organization/tenant
   codes and display names. Discovery excludes `cfex_file_center` and
   `cfex_partner_center`; do not reconstruct or offer those excluded memberships.
2. If the user specifies neither organization nor tenant, use the returned
   `preferredOrgTenant`. This may be the server's fallback when the user's stored
   preference is excluded. If no memberships remain, explain that CFEX
   organization/tenant access is required and stop contextual calls.
3. Honor explicit user selections. Match names or codes against the discovered
   memberships and use the exact returned `orgCode` and `tenantCode`. For a partial
   selection, use its unique matching pair; ask the user when several pairs match.
   If nothing matches, explain the available choices without inventing identifiers.
4. Pass the selected codes as `organizationCode` and `tenantCode` on every call to
   `whoami`, `get_default_organization_ids`, and `get_hourly_usage`. Never infer MCP
   context from OAuth token claims or a previous consent selection.
5. When the user changes context, resolve the new pair from discovery, refreshing
   discovery if needed. Fetch default IDs again before using IDs in that context.
   Keep conversational selection separate from the user's stored preference;
   selecting a context does not update that preference.

## Use the tools

- `hello`: optional connection check; no organization or tenant is needed.
- `get_available_organizations_and_tenants`: discover valid pairs and the preferred
  pair; no organization or tenant input is needed.
- `whoami`: pass both selected codes. Show profile details, organization/tenant
  display names, and `roleDisplayName` when relevant. Its role applies to the
  selected pair, not every organization the user belongs to.
- `get_default_organization_ids`: pass both selected codes to obtain
  `marketplaceId`, `submarketplaceId`, and `scenarioId`. Call before any tool needing
  those IDs and do not reuse IDs after switching context.
- `get_hourly_usage`: pass both selected codes plus `year`, `month`, `timeZone`,
  and `meterId`. Ask for the meter ID if missing. Default an omitted year or month
  to the current year or month in the user's timezone. Use the user's IANA timezone
  for an omitted `timeZone`; ask if it is unknown. Analyze the returned `usageUnit`
  and raw records (`startDateTime`, `value`) without inventing missing usage data.

## Permissions and failures

- All current data tools require MCP read permission. The server checks current
  membership for the exact selected organization and tenant on every contextual
  call; a successful earlier call does not guarantee continuing access.
- If a write tool is available in a later server version, it also requires MCP
  write permission and a recognized role above Viewer in the selected tenant.
  The highest assigned role in that exact tenant determines access. Report the
  server's permission error and role display name when provided; do not infer
  write permission solely from OAuth scopes or a role held in another tenant.
- On a membership error, refresh discovery and resolve an available pair with the
  user. Do not silently replace an explicit selection or repeatedly retry a
  denied operation. Preserve the request reference when reporting a tool failure.
- `reauthorize` has been removed. Context switching uses tool parameters and does
  not require reconnecting. If required tools are unavailable, report the mismatch
  and ask for the plugin/server to be updated rather than using token context as
  a fallback.
