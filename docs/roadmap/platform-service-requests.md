# Platform Service Requests

Request anything from the MLOps team with an issue form in
[dig-mlops-workspaces](https://github.com/AkerBP/dig-mlops-workspaces/issues/new/choose).
All request forms live there; other MLOps repositories only link to it.

| Need | Form |
| --- | --- |
| New workspace | [Workspace Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=05-workspace-request.yml) |
| GitHub Actions or workload access; workspace group owner changes | [Access Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=06-access.yml) |
| Compute, quota or network change | [Compute / Quota / Network](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=07-compute-quota-network.yml) |
| Online endpoints in your workspace, questions, anything else | [Other Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=08-other-request.yml) |
| Add a model to the internal catalog | [Catalog: Add a Model](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=09-add-model.yml) |
| Internal catalog access | [Catalog: Access](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=10-catalog-access.yml) |
| Online endpoint for a catalog model | [Other Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=08-other-request.yml) |

## Handling

| Step | What happens | Who |
| --- | --- | --- |
| Open | Form adds `service-request`, `request:<type>` and project 18 (may be skipped for requesters without project access). Triage adds `env:*` and `scope:catalog\|private` and posts an acknowledgement. | Bot |
| Validate | Checks admin account and repository format, that the workspace exists, and the fields each Access type needs. Problems → `needs-info` and a comment; editing the issue re-runs the check. | Bot |
| Workspace access | Not a request: group owners add members to the workspace's `sg-…` groups, or the user requests the company access package ([role bundles](../infrastructure/azure-ml-rbac-role-bundles.md)). | Group owner |
| Handle | Do the work. Catalog work happens in dig-mlops-internal-models; its PR closes the request with `Closes AkerBP/dig-mlops-workspaces#<n>`. | Maintainer |
| No reply | `needs-info` service requests are marked `stale` after 7 days and closed after 14. | Bot |
| Reporting | The daily MLOps report lists open service requests and their age. | Bot |

Triage and stale-close live in
[dig-mlops-workflows](https://github.com/AkerBP/dig-mlops-workflows)
(`service-request-triage.yaml`, `service-request-maintenance.yaml`,
`actions/service-request`), called from `.github/workflows/service-requests.yml`
at `@v1`. They use `GITHUB_TOKEN` only.

Include the workspace and environment in each request.
Describe related needs in one issue; separate requests are not required.

## Request types

| Request | Key information |
| --- | --- |
| Add a model or version (catalog) | Only for `mlw-datasciencews-dev`: model/source, requested version, purpose, license and any known compute or test needs. |
| Online endpoint | Request a catalog endpoint or approval to deploy in a private workspace. Include why it is needed and who owns the cost. |
| Workspace access | Internal catalog or private workspace: admin account, requested access or group ownership change, and reason. For temporary access, put the end date in the reason; removal is manual. |
| Azure access for GitHub Actions | Add another repository to a workspace, change its access or remove it. Include repository, required permissions when applicable, and GitHub environment or branch. |
| Azure access for workloads | Cluster, endpoint or application UMI: workload, identity, target resource, permissions and requested change. |
| Compute/quota/network change | Change requiring MLOps action: workload, region, reason, compute/quota or network requirements, and relevant errors. |

## Category details

### Add a model or version

Applies only to `mlw-datasciencews-dev`.

- **Model:** Name and source link (e.g. Hugging Face).
- **Version:** Which version to add, if known.
- **Purpose:** What you want to use the model for.
- **License:** Link, if known.
- **Requirements:** Any known compute needs or tests needed to verify it works.

### Online endpoint

#### Internal model catalog

The internal catalog supports non-sensitive data only and uses authenticated
public endpoints.

Every catalog model gets a batch endpoint. If you need real-time responses,
request an online endpoint that MLOps deploys and manages.

- **Model:** Name and version to serve.
- **Purpose:** Why batch is not sufficient.
- **Callers:** Applications or services that will use the endpoint, including their calling identity if known.
- **Expected usage:** How often it will be called and any response-time needs, if known.
- **Owner:** Who owns the service and its running costs.

#### Your private workspace

Request approval to enable online endpoints if not already enabled.
MLOps updates the workspace configuration; your team deploys and manages the endpoints.

- **Purpose:** Why you need real-time inference rather than batch.
- **Owner:** Who owns the service and its running costs.

For a new workspace, request this in the existing
[Workspace Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=05-workspace-request.yml) form instead.
See the [approval policy](../adrs/2026-10-02-online-endpoint-approval-and-private-egress.md).

### Workspace access

#### Internal model catalog

Request access through the catalog's Entra ID groups:
`sg-dig-aml-datasciencews-<env>-sc-<tier>` (dev/prod; analyst/scientist/admin).

- **User:** Admin account sign-in name, e.g. `admin.john.doe@akerbp.com`.
- **Access:** Analyst, scientist or admin.
- **Change:** Add or remove access, or change access level.
- **Reason:** Why the access is needed.

#### Your private workspace

Existing Entra ID group owners manage workspace access. Use this request to change
group owners or resolve access issues they cannot handle.

- **User:** Admin account sign-in name, e.g. `admin.john.doe@akerbp.com`.
- **Group:** Entra ID group name, if known.
- **Change:** What access or group ownership should change.
- **Reason:** Why the change is needed.

Being a group owner lets you manage membership; you must also be a member to
receive the group's workspace access.

### Azure access for GitHub Actions

The repository included in the Workspace Request gets access during provisioning.
Use this request to add another repository to the workspace, change existing
access or remove it.

Workflows sign in to Azure using a user-assigned managed identity (UMI), without
stored Azure passwords or client secrets. MLOps configures which repository and
GitHub environment or branch can use it, and what it can access.

- **Repository:** Link to the GitHub repository.
- **Change:** Add a repository, change permissions or sign-in rules, or remove access.
- **Permissions:** What the repository needs to do in the workspace, e.g. submit jobs or deploy endpoints. Not needed for access removal or sign-in-rule changes only.
- **GitHub environment or branch:** Which should be allowed to sign in, e.g. the `dev` environment or `main` branch.
- **Identity:** Existing UMI name or client ID, if known.

### Azure access for workloads

Request access for a job, endpoint or application using a UMI, including access
to resources outside its workspace. The target service must support authentication
with that identity.

- **Workload:** Which job, endpoint or application needs access, and where it runs.
- **Identity:** Existing UMI name or client ID, if known.
- **Resource:** Name or link to the resource it needs to access, e.g. a storage container, Key Vault or model endpoint.
- **Permissions:** What it needs to do, e.g. read data or call an endpoint.
- **Change:** Add, change or remove access, or set up a new identity.

MLOps identifies the appropriate UMI and coordinates the required access.

### Compute/quota/network change

Request compute, quota or network changes that your team cannot make within
the workspace's existing permissions and limits.

- **Change:** What needs to change and why.
- **Workload:** Which job or service is affected.
- **Region:** Azure region where the change is needed.
- **Compute/quota:** VM size or family, current quota usage/limit and requested limit, where applicable.
- **Network:** What needs to connect to what, including source, destination and port if known.
- **Errors:** Relevant error messages, if any.
- **Cost:** Expected cost impact, if known.
