# Specification: Foundry VTT on Azure – Solution Accelerator

**Version:** 1.0  
**Last Updated:** 2026-12-10
**Owner:** @PlagueHO

## 1. Purpose & Scope

Provide an unambiguous infrastructure specification for deploying Foundry Virtual Table Top (Foundry VTT) to Microsoft Azure using Bicep and the Azure Developer CLI (azd).
Audience: Azure engineers, DevOps practitioners, and CI/CD pipelines (LLMs or humans) requiring deterministic deployment behaviour.

## 2. Definitions

| Term | Definition |
|------|------------|
| FVTT | Foundry Virtual Table Top |
| AVM | Azure Verified Module |
| ACA | Azure Container Apps |
| ACI | Azure Container Instance |
| Web App | Azure App Service (Linux Container) |
| VNet | Virtual Network |
| PE | Private Endpoint |
| Bastion | Azure Bastion Host |
| KV | Azure Key Vault |

## 3. Requirements, Constraints & Guidelines

- **R-1**: Deployment must succeed via `azd up` using `infra/main.bicep` without manual pre-reqs beyond azd login.  
- **R-2**: Support three compute modes: `Web App` (default), `Container Instance`, and `Container App`.  
- **R-3**: All resources share a common *environment name* to guarantee global uniqueness.  
- **R-4**: When `computeService == 'Web App'` or `computeService == 'Container App'` and `deployNetworking == true`, resources MUST be isolated in a VNet with PEs for Storage and KV.
- **R-5**: All secrets (storage key, Foundry credentials) MUST reside in KV; Web App and Container App MSI granted **Key Vault Secrets User**.
- **R-5a**: Initial Web App and Container App creation MUST use a pre-created user-assigned managed identity for Key Vault secret references. For each compute mode, the Key Vault, its secrets, private connectivity when enabled, and the identity's **Key Vault Secrets User** assignment MUST deploy before the app.
- **R-6**: Storage account name ≤ 24 lower-case alphanumerics and may be locked (`CanNotDelete`) when `storageResourceLockEnabled == true`.
- **R-7**: Container App deployments MUST use a Consumption workload profile and support scale-to-zero (`minReplicas: 0`).
- **R-8**: The Foundry Web App MUST set the AVM parameter `outboundVnetRouting.allTraffic` to `effectiveDeployNetworking`. It MUST NOT use the nested `siteConfig.vnetRouteAllEnabled` setting. With networking disabled, routing MUST be false and VNet integration MUST be absent.
- **C-1**: ACI deployments cannot use VNets (Azure limitation).
- **C-2**: The current Azure Files mount uses a storage account key. The deployment environment must permit Shared Key authorization. Web App checks must reject effective `allowSharedKeyAccess: false` before readiness polling. A `null` value retains Azure's default that permits Shared Key access. Policy exclusions require policy-owner approval; approved CI exclusion tags must be limited to uniquely named test resource groups that are deleted after each case. Production must remain unchanged.
- **G-1**: Use AVM modules (`br/public:avm/*`) for all Azure resources.  
- **G-2**: Tags must at minimum include `azd-env-name`.  
- **G-3**: Optional components (Bastion, DDB-Proxy, diagnostics) are toggled via boolean parameters.

## 4. Interfaces & Data Contracts

### 4.1 Bicep Parameters (excerpt)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `environmentName` | string | — | Globally unique env prefix |
| `location` | string | — | Azure region |
| `computeService` | string | `'Web App'` | `Web App` \| `Container Instance` \| `Container App` |
| `resourceGroupTags` | object | `{}` | Extra resource group tags only; required `azd-env-name` takes precedence |
| `deployNetworking` | bool | `true` | VNet & PEs for Web App |
| `foundryUsername` / `foundryPassword` / `foundryAdminKey` | secure string | — | Foundry VTT creds |

*See [infra/main.bicep](../infra/main.bicep) for full list.*

### 4.2 Outputs (excerpt)

| Output | Example | Purpose |
|--------|---------|---------|
| `FOUNDRY_VTT_URL` | `https://myenv.azurewebsites.net/` | Entry URL for users |
| `KEY_VAULT_NAME` | `kvmyenv` | Reference for pipelines |
| `LOG_ANALYTICS_WORKSPACE_RESOURCE_ID` | `/subscriptions/...` | Diagnostics target |

## 5. Rationale & Context

Foundry VTT is stateful; Azure Files provides persistent SMB storage mounted into the container at `/data`.
Private-endpoint isolation (Web App scenario) meets Zero-Trust goals and demo WAF best practices.
Parameterisation allows hobby users (ACI) or production-grade deployments (Web App + VNet).

## 6. Examples & Edge Cases

```sh
# Edge-case: deploy lightweight ACI without networking
azd env set AZURE_COMPUTE_SERVICE "Container Instance"
azd env set AZURE_DEPLOY_NETWORKING "false"
```

```sh
# Example: premium storage, diagnostics enabled
azd env set AZURE_STORAGE_CONFIGURATION "Premium_100GB"
azd env set AZURE_DEPLOY_DIAGNOSTICS "true"
```

```sh
# Standard Web App deployment (defaults: networking enabled, SKU P0v3)
azd env set AZURE_COMPUTE_SERVICE "Web App"
```

```sh
# Web App deployment WITHOUT networking (public endpoints)
azd env set AZURE_COMPUTE_SERVICE "Web App"
azd env set AZURE_DEPLOY_NETWORKING "false"
```

```sh
# Web App on premium plan (higher SKU)
azd env set AZURE_COMPUTE_SERVICE "Web App"
azd env set AZURE_APP_SERVICE_PLAN_SKUNAME "P0v3"
```

```sh
# Web App with DDB-Proxy and Bastion Host
azd env set AZURE_COMPUTE_SERVICE "Web App"
azd env set AZURE_DEPLOY_DDB_PROXY "true"
azd env set AZURE_BASTION_HOST_DEPLOY "true"
```

```sh
# Container App with scale-to-zero (lowest cost)
azd env set AZURE_COMPUTE_SERVICE "Container App"
azd env set AZURE_CONTAINER_APP_MIN_REPLICAS "0"
```

```sh
# Container App with DDB-Proxy and diagnostics
azd env set AZURE_COMPUTE_SERVICE "Container App"
azd env set AZURE_DEPLOY_DDB_PROXY "true"
azd env set AZURE_DEPLOY_DIAGNOSTICS "true"
```

```sh
# Container App without networking (public endpoints)
azd env set AZURE_COMPUTE_SERVICE "Container App"
azd env set AZURE_DEPLOY_NETWORKING "false"
```

## 7. Validation Criteria

1. `azd up` completes with zero errors in all three compute modes.
1. URL in output responds with HTTP 200.
1. KV contains four secrets; the selected Web App and Container App user-assigned managed identities can read them.
1. If `deployNetworking == true`, public network access on Storage and KV is **Disabled**.
1. GitHub Actions workflow passes using Workload Identity Federation.
1. Container App scales to zero replicas when idle (`containerAppMinReplicas == 0`).
1. CI test resource group names must identify the exact run and attempt. Preflight must reject an existing group. After partial provisioning, failure, or step timeout, cleanup must attempt azd teardown and independently verify group deletion through ARM HTTP 404. Fallback deletion requires the exact test name and ownership tag. Cleanup failures must fail the job. Container App service-managed groups must be checked without direct deletion. Runner loss and hard cancellation remain outside in-job cleanup guarantees.
1. For an isolated Web App test, verify both networking-enabled and networking-disabled deployments. Confirm effective `outboundVnetRouting.allTraffic`, VNet integration, and all four resolved Key Vault references.
1. Confirm the application container mounts the expected Azure Files SMB share at `/data` and Foundry starts successfully. An HTTP 200 response or a configured storage mount alone is not sufficient evidence. If application-container mount evidence is unavailable, runtime verification remains blocked.
1. Isolated CI Web App cases must capture current application-container `/proc/self/mountinfo` through the authenticated App Service terminal. Require exactly one `/data` CIFS mount for the expected account/share. Bound capture time and output size. Retain only the mount point, file system, share source, capture time, and method; do not retain raw terminal output, mount options, or secrets. Missing access or evidence must fail the case without preventing cleanup. Do not change the image, enable public SCM access, or broaden permissions to force capture.
1. Obtain separate approval for paid test resources and cost limits before deployment. Do not modify production without separate approval. Delete isolated test resources after each case, including after failure.

## 8. Related Specifications / Further Reading

- [Azure Developer CLI (azd)](https://aka.ms/azd)
- [Foundry VTT Documentation](https://foundryvtt.com)
- [Felddy Foundry VTT Docker Image repo](https://github.com/felddy/foundryvtt-docker)
- [MrPrimate Foundry VTT DDB Proxy](https://github.com/MrPrimate/ddb-proxy)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Azure Verified Modules](https://aka.ms/avm)
- [App Service VNet routing](https://learn.microsoft.com/azure/app-service/configure-vnet-integration-routing)
- [Azure Verified Modules](https://aka.ms/avm)
