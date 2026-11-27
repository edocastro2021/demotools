# Data Engineering Tools & Notebooks

**A collection of practical tools, reusable notebooks, and automation utilities for modern data engineering.**

This repository contains tools, scripts, notebooks, and implementation examples designed to solve real-world challenges in data engineering, analytics, cloud platforms, and data operations.

The primary focus is Microsoft Fabric and the Microsoft data ecosystem, with additional resources for Azure, Python, Apache Spark, SQL, and related technologies.

Rather than providing isolated code snippets, the goal is to share **practical, reusable solutions** that can be adapted to different environments and projects.

## Objectives

- **Solve real problems:** Share utilities developed around practical engineering and operational challenges.
- **Promote reusability:** Build configurable tools that can be applied across multiple projects and environments.
- **Simplify administration:** Automate repetitive tasks and reduce manual operational effort.
- **Share knowledge:** Document implementation approaches, technical considerations, and lessons learned.
- **Encourage collaboration:** Provide examples that others can extend, improve, and contribute to.

## 🛠️ Technologies

The repository may include resources related to:

- **Microsoft Fabric:** Lakehouse, Warehouse, Notebooks, Data Pipelines, Dataflows Gen2, OneLake, and REST APIs.
- **Apache Spark & PySpark:** Distributed processing, Delta Lake, performance optimization, and data transformations.
- **Microsoft Azure:** Cloud integrations, storage, automation, and data services.
- **Python:** Administrative utilities, data processing, API integrations, and automation.
- **SQL:** Data engineering patterns, query optimization, and database operations.
- **Power BI:** Semantic models, performance considerations, and analytical solutions.



## Available Tools

### Microsoft Fabric

| Tool | Description | Technology |
|---|---|---|
| [Fabric Workspace Recycle Bin Cleaner](Fabric_Workspace_Recycle_Bin_Cleaner.ipynb) | Inspect and permanently delete eligible items from a Microsoft Fabric Workspace recycle bin using REST APIs, with safeguards and dry-run support. | Python, Fabric REST API |
| [Fabric Delta Small File Inspector](Fabric_Delta_Small_File_Inspector.ipynb) | Inspect Delta tables in an attached Fabric Lakehouse, report file counts and average file sizes, flag potential small-file issues using configurable thresholds, and optionally examine active file sizes. Read-only by default. | PySpark, Delta Lake, Microsoft Fabric |
| [Fabric Workspace and Capacity Inventory](fabricworkspacecapacityinventory) | Inventory tenant Fabric capacities and active workspaces in Azure Cloud Shell, match workspaces to active or suspended capacities, identify unresolved capacity assignments, display a summary table, and export the results to CSV. | Bash, Azure CLI, Fabric REST API, Power BI REST API |
| [Fabric Capacity Changer](fabriccapacitychanger) | Migrate one or all active workspaces between Microsoft Fabric capacities. Supports suspended source capacities, validates capacity names and regions, previews the migration, requires explicit confirmation, verifies assignments, and exports results to CSV. | Bash, Azure CLI, Fabric REST API, Power BI REST API |

### Fabric Delta Small File Inspector

Small-file proliferation can increase metadata overhead and reduce scan efficiency, but **file count alone is not proof of a performance issue**. This utility helps prioritize investigation by reporting table-level metadata and configurable candidate thresholds.

**Capabilities:**

- Discover and inspect Delta tables in a selected Lakehouse database.
- Report approximate table size, file count, and average file size using Delta metadata.
- Highlight tables that meet user-configurable screening thresholds.
- Optionally perform a deeper, potentially expensive inspection of active file sizes.
- Produce a summary of candidates for further investigation.

**Quick start:** Import the notebook into Microsoft Fabric, attach the target Lakehouse, review the configuration cell, and run the metadata-only scan first. Enable deeper inspection only when needed.

**Notebook:** [`Fabric_Delta_Small_File_Inspector.ipynb`](microsoft-fabric/performance/fabric-delta-small-file-inspector/Fabric_Delta_Small_File_Inspector.ipynb)  
**Documentation:** [`README.md`](microsoft-fabric/performance/fabric-delta-small-file-inspector/README.md)

Additional tools and notebooks will be published progressively.

## Getting Started

1. Browse the repository and select the tool or notebook that addresses your scenario.
2. Read its documentation, prerequisites, and required permissions.
3. Download or clone the repository.
4. Configure the parameters for your environment.
5. Test the solution in a non-production environment before using it in production.

Each utility should include its own usage instructions, configuration details, and relevant technical considerations.

## Security and Best Practices

The utilities in this repository are intended to encourage safe, maintainable, and responsible automation.

Before executing any tool:

- Review the source code and understand its behavior.
- Use the principle of least privilege.
- Never hardcode credentials, tokens, or confidential information.
- Validate permissions and configurations.
- Prefer dry-run or preview modes when supported.
- Exercise additional caution with destructive operations.
- Test changes before implementing them in production.

**Important:** Some utilities perform administrative actions, including permanent deletion of resources. Always review their impact and ensure that you have the appropriate authorization. Read-only tools such as the Delta Small File Inspector should be used as a starting point for investigation, not as an automated performance verdict.

## Contributions

Contributions, suggestions, issue reports, and improvements are welcome.

If you have an idea for a new utility, discover an issue, want to improve an existing implementation, or submit a pull request.

The objective is to build a practical collection of resources that benefits the broader data engineering community.

## Documentation and References

Where applicable, utilities will reference official documentation from Microsoft and other technology providers.

Key resources:

- [Microsoft Fabric Documentation](https://learn.microsoft.com/en-us/fabric/)
- [Microsoft Fabric REST API](https://learn.microsoft.com/en-us/rest/api/fabric/)
- [Microsoft Fabric Notebooks](https://learn.microsoft.com/en-us/fabric/data-engineering/how-to-use-notebook)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [Delta Lake Documentation](https://docs.delta.io/)

## Disclaimer

The code and examples in this repository are provided for educational, demonstration, and reference purposes.

Although the tools are designed with reusability and operational considerations in mind, they may require adjustments for specific environments, configurations, permissions, and platform versions. The author makes no guarantees about compatibility, performance, accuracy, or suitability for any particular use case.

Always review, validate, and test the code before deploying it in production.

The repository is an independent community resource and is not an official Microsoft product.

---

**Built from real-world data engineering challenges. Shared to make everyday engineering easier.**

⭐ If you find these tools useful, consider starring the repository.
