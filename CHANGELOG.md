# Change log for foundryvtt-azure

The format is based on and uses the types of changes according to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Isolated Web App CI cases now require live application-container CIFS mount evidence at `/data` and retain a secret-safe JSON artifact before cleanup. Terminal access does not require an SSH server or a changed container image.
- Added Azure Container Apps as a third compute service option (`Container App`), supporting scale-to-zero, VNet integration, Key Vault secret references via managed identity, Azure Files storage, diagnostics, and optional DDB-Proxy deployment. Closes #37.
- Added `AZURE_CONTAINER_APP_MIN_REPLICAS` configuration parameter. Maximum replicas is hardcoded to `1`.
- Added `ContainerApp` GitHub Environment and CI test job in `continuous-testing.yml`.
- Added focused Web App regression checks and sequential test cases with networking enabled and disabled. Runtime Azure Files mount evidence remains a separate required check.
- Added optional resource group tags and an opt-in Web-App-only CI run for policy-owner-approved test exclusions. Test tags default to empty, production workflows are unchanged, and isolated cases verify resource group deletion.

### Changed

- Expanded the README GitHub Actions deployment guide with setup steps, workload identity permissions, name-based and immutable OIDC subjects, configuration tables, manual run instructions, result checks, troubleshooting, and three setup and deployment screenshots. Closes #23.
- Aligned Dependabot with the `dependabot-monthly-v1` monthly maintenance policy while keeping security updates event-driven.
- Updated `effectiveDeployNetworking` to enable VNet deployment for both Web App and Container App compute services.
- Updated specification, AGENTS.md, and README.md to reflect three compute modes.
- Updated AVM Web App to `0.24.0`, VNet to `0.10.2`, NSG to `0.5.4`, Storage Account to `0.33.1`, and Key Vault to `0.14.2`. App Service Plan and private DNS modules remain at their current published versions.

### Fixed

- Set the Foundry Web App HTTPS proxy settings to prevent rejected HTTPS WebSocket connections and restore the license agreement form. Fixes #73.
- Fixed Web App Key Vault secret deployment order with an AVM user-assigned managed identity. The vault, secrets, and access assignment now deploy before the app applies secret references and its Azure Files mount. Relates to #59; live Azure acceptance remains unverified.
- Fixed Container App Key Vault secret deployment order with an AVM user-assigned managed identity. The vault, secrets, and access assignment now deploy before the app.
- Container App CI provisioning now has a separate 40-minute limit. All compute tests use run-specific targets, capture safe deployment diagnostics, stop matching active deployments, and verify cleanup independently of azd outputs. Guarded fallback deletion cannot report success until ARM returns HTTP 404. Relates to #67; live Azure acceptance remains unverified.

- Automatic Web App CI tests can use approved policy-exclusion tags from the `WebApp` GitHub environment. Test scope is checked before provisioning and cleanup; production and other compute environments do not inherit these tags.
- Live Web App mount capture now waits for a terminating newline before parsing JSON, so a WebSocket frame split inside the mount record does not cause a false failure.
- Web App tests now stop before readiness polling when the deployed storage account disables Shared Key access, even if the template requests it. The error identifies the account-key mount requirement without bypassing Azure Policy or changing production. Relates to #59; runtime acceptance remains unverified.
- Set Key Vault public access explicitly from the effective networking flag. Private deployments disable public access; deployments without networking use the intended authenticated public endpoint.
- Improved Web App test failure messages to distinguish unresolved Key Vault reference statuses, HTTP request failures, HTTP status errors, and responses that do not identify Foundry. HTTP response bodies are not printed.
- Added bounded retries for Azure management requests and time limits for test steps. Reference-status transport failures use the existing readiness retry limit instead of ending the test at the first reset connection.
- Added a separate Copilot code review setup without Azure login so reviews do not fail when Azure login inputs are missing. The shared cloud-agent setup remains unchanged. Fixes #61.
- Set the Foundry Web App's `outboundVnetRouting.allTraffic` AVM parameter to `effectiveDeployNetworking` instead of the old nested `siteConfig.vnetRouteAllEnabled` setting. This configures routing for private Key Vault access and the Azure Files mount without changing networking-disabled deployments. Relates to #59.

## [2.0.0] - 2025-05-24

### Changed

- Updated the Bicep deployment to use Azure Verified Modules [https://aka.ms/avm](https://aka.ms/avm).
- Added support for deployment via Azure Developer CLI (azd).
- Converted GitHub Actions workflow to use Azure Developer CLI (azd) to
  deploy the Bicep template.

## [0.6.0] - 2025-02-15

### Changed

- Put App Service and Storage Account into VNET to improve security.
- Added support for deploying Bastion into VNET for access to Storage
  Account and diagnostics.
- Added private zone to VNET for DNS resolution of the Storage Account.

## [0.5.2] - 2025-02-15

### Changed

- Updated App Service Bicep deployment to remove uneccessary depends on.
- Added Healthcheck to the Foundry Web App deployment for DDB Proxy.

## [0.5.1] - 2024-10-06

### Changed

- Updated Bicep resource versions to latest for Azure App Service and
  Storage.
- Set `alwaysOn` to `true` for the Foundry Web App.
- Update Foundry Web App Deployment to get the storage account key via
  `2023-05-01` API version.

## [0.5.0] - 2024-06-01

### Added

- Added support for P0V3 App Service Plan SKU in Bicep.

### Fixed

- Prevent duplicate Azure deployment names.

## [0.4.0] - 2022-11-07

### Changed

- Change default App Service Plan to P1V2.
- Converted App Service plan SKU to B3 and added support for B2 & B3.

## [0.3.0] - 2022-10-14

### Changed

- Converted workflow to use Workload Identity Federation.

## [0.2.0] - 2021-08-20

### Added

- Added support for deploying to App Service Plans.

### Changed

- Changed the container start up limit in the Web App deployment to 1800 seconds (maximum) to account for additional start-up time with many modules.
- Reduced default file share size to 100 GB and eliminated silly sizes.
