# Aker BP MLOps Workspaces

This repository is the central source of truth for provisioning and managing Azure Machine Learning workspaces used by Aker BP projects. It turns workspace requests into consistent, version-controlled infrastructure while keeping environment, networking, compute, identity, and monitoring settings visible and reviewable.

It provides:

- Environment-specific workspace configuration under [workspaces/](./workspaces/)
- Infrastructure-as-Code and automation for provisioning Azure resources
- Validation and generation scripts for configuration, Terraform variables, and workspace documentation
- Platform guidance, how-to guides, security documentation, and Architecture Decision Records (ADRs)
- A shared overview of active MLOps projects and their workspaces

This repository manages the workspace platform. Model development happens in project repositories based on the [MLOps Starter Kit](https://github.com/AkerBP/dig-mlops-starter-kit), which supplies the training, evaluation, deployment, and CI/CD patterns used inside those workspaces.

## 📨 Need something from MLOps?

Open an issue with the matching form in this repository:

| Need | Form |
| --- | --- |
| New workspace | [Workspace Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=05-workspace-request.yml) |
| Workspace, GitHub Actions or workload access | [Access Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=06-access.yml) |
| Compute, quota or network change | [Compute / Quota / Network](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=07-compute-quota-network.yml) |
| Internal model catalog: model, access, endpoint | [Catalog forms](https://github.com/AkerBP/dig-mlops-workspaces/issues/new/choose) |
| Anything else | [Other Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=08-other-request.yml) |

Details: [platform service requests](./docs/roadmap/platform-service-requests.md).

## 🚀 Request a New Workspace

Use the [Workspace Request](https://github.com/AkerBP/dig-mlops-workspaces/issues/new?template=05-workspace-request.yml) form.

See [workspaces/README.md](./workspaces/README.md) for the full workflow, folder structure, and naming conventions.

## 📚 Helpful Information

### Documentation

The documentation for this repository can be found in the [GitHub Pages documentation site](https://github.com/AkerBP/dig-mlops-workspaces).

A great place to get started is with our [Developer Handbook](./docs/developer-handbook.md).

Architectural decisions and their context are documented in the [Architecture Decision Records (ADRs)](./docs/adrs/index.md).

### 🧰 MLOps Starter Kit

The [MLOps Starter Kit](https://github.com/AkerBP/dig-mlops-starter-kit) is the companion repository that teams fork to build and ship models on the platform. Its documentation is split into three guides, each aimed at a different audience and stage of the MLOps journey.

#### 1. 🏁 Onboarding Guide (How-To)

**Audience:** First-time users who want to get a model into production quickly.

A linear, step-by-step path from zero to a deployed model, provisioning a workspace, forking the repo, wiring up secrets, setting up your local environment, and running your first training pipeline. Follow this end-to-end before branching out to the handbooks.

Start here: [How-To Guide](https://github.com/AkerBP/dig-mlops-starter-kit/tree/main/docs/how-to)

#### 2. 🧪 Data Scientist Handbook

**Audience:** Data scientists actively building and shipping models with the starter kit.

Topic-based reference for everyday work: implementing the adapter, configuring training and datasets, running pipelines locally and on AML, choosing between online and batch endpoints, evaluation gates, retraining strategies, and best practices. Read these as needed during, or once you've completed onboarding.

Browse: [Data Scientist Handbook](https://github.com/AkerBP/dig-mlops-starter-kit/tree/main/docs/data-scientist-handbook)

#### 3. 🛠️ Developer Handbook

**Audience:** Engineers contributing to the MLOps platform itself, the SDK, workflows, and infrastructure.

Covers repo layout, SDK development and release process, GitHub Actions workflow design, infrastructure-as-code, the CI/CD chain, compute and environment management, and monitoring. Use this when extending or maintaining the starter kit, not when consuming it.

Browse: [Developer Handbook](https://github.com/AkerBP/dig-mlops-starter-kit/tree/main/docs/developer-handbook)

## 🚧 Ongoing Projects

The following MLOps workspaces are currently provisioned or in progress. Each workspace is defined by config files under [workspaces/](./workspaces/) and follows the `{scope}-aml-{app}-{region_code}` naming convention.

| Workspace | Scope | Description |
| --------- | ----- | ----------- |
| [dig-aml-datasciencews-sc](./workspaces/dig-aml-datasciencews-sc/) | Digital | Shared data science workspace |
| [dig-aml-leakdetection-sc](./workspaces/dig-aml-leakdetection-sc/) | Digital | Leak detection models |
| [dig-aml-pnidparsing-sc](./workspaces/dig-aml-pnidparsing-sc/) | Digital | P&ID diagram parsing |
| [dig-aml-scourdetection-sc](./workspaces/dig-aml-scourdetection-sc/) | Digital | Scour detection |
| [dig-aml-pnadisabled-sc](./workspaces/dig-aml-pnadisabled-sc/) | Digital | Private (public network access disabled) workspace |
| [exp-aml-goosemlops-sc](./workspaces/exp-aml-goosemlops-sc/) | Expres | Goose MLOps experimentation |
| [ops-aml-aivision-sc](./workspaces/ops-aml-aivision-sc/) | OPS | AI vision |
| [ops-aml-changedetection-sc](./workspaces/ops-aml-changedetection-sc/) | OPS | Change detection |
| [ops-aml-yggchangedetect-sc](./workspaces/ops-aml-yggchangedetect-sc/) | OPS | Ygg change detection |

> All regions are Sweden Central (`sc`). See each workspace folder's `config.*.yaml` for environment-specific settings.
