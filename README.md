# Builder Specification: Personal Thin-Layer Agentic CAD Environment

## 1. Purpose of this document

Build a personal, agent-controlled CAD and additive-manufacturing workspace that is small enough for a laptop with 4 CPU cores and 16 GB RAM. The workspace must use a cloud-hosted Mistral model for language reasoning and a local OpenCode harness for tools, files, shell commands, and workflow execution.

This is an implementation brief for another LLM or engineering agent. It is not a request to make the language model responsible for geometric or physical correctness. Deterministic programs must validate every generated artifact.

Reference use case: a parametric bike helmet shell, pads, and retention components. The same architecture should work for other personal mechanical parts.

## 2. Required tool set

Implement the following tools, with the stated responsibilities:

| Tool | Required role | Placement |
| --- | --- | --- |
| OpenCode | Local agent harness, MCP client, shell and file tool runner | Laptop |
| Mistral cloud LLM | Code generation, planning, explanation, and iteration through the Mistral API | Cloud API |
| CadQuery | Python parametric B-rep CAD, assemblies, STEP, 3MF, AMF, and STL export | Laptop |
| SolidCraft | Interactive and agent-driven parametric CAD, native design inspection, MCP and CLI control | Laptop |
| PartCAD | Versioned CAD packages, `partcad.yaml`, parts, assemblies, materials, renders, tests, and digital-thread metadata | Laptop |
| DVC | Version large meshes, exports, simulation outputs, and G-code while Git versions source code | Laptop plus optional remote storage |
| Snakemake | Reproducible dependency graph from CAD export through mesh, visualization, optimization, and slicing | Laptop |
| ToPy | Topology optimization experiments for suitable 2D and 3D structural problems | Isolated legacy environment or container |
| PyVista | Mesh inspection, screenshots, off-screen rendering, and result visualization | Laptop |
| Cura / CuraEngine | Printer profiles, STL preparation, and headless G-code generation | Laptop |
| Gmsh | Parametric `.geo` scripts, small and medium 3D meshes, `.msh` output, and mesh quality inspection | Laptop for small jobs |

Interpretation: "CuraSlicer" in the request is treated as Ultimaker Cura together with CuraEngine. If a different slicer was intended, replace only the slicer adapter and printer-profile configuration.

## 3. Non-goals and constraints

- Do not install a local LLM or require a local GPU.
- Do not build a production FEM, CFD, DEM, or materials-simulation stack in this personal environment.
- Do not run large topology-optimization campaigns on the 16 GB laptop. ToPy is an optional, isolated component.
- Do not treat a rendered image, an LLM statement, or a successful solver exit code as proof of safety.
- Keep the interactive CAD layer thin. Heavy jobs must be explicitly deferred or moved to a later cloud environment.
- Use millimetres as the default CAD unit and record units in every artifact manifest.
- Prefer open formats: STEP for CAD exchange, 3MF for additive manufacturing, STL for slicing and mesh input, `.geo` and `.msh` for Gmsh, and standard mesh formats for PyVista.

## 4. Target architecture

Use four layers:

1. **Agent control plane:** OpenCode on the laptop, connected to Mistral through the Mistral API.
2. **CAD and package layer:** CadQuery, SolidCraft, and PartCAD on the laptop.
3. **Reproducibility layer:** Git, DVC, Snakemake, parameter files, tests, and artifact manifests.
4. **Physical preparation layer:** Gmsh, PyVista, optional ToPy, and Cura/CuraEngine on the laptop.

The data flow is:

```text
User request
    -> OpenCode + Mistral
    -> CadQuery code or SolidCraft MCP commands
    -> PartCAD package and Git-tracked source
    -> deterministic geometry checks
    -> STEP / 3MF / STL exports
    -> Gmsh mesh or CuraEngine G-code
    -> PyVista inspection and pipeline report
    -> DVC-tracked artifacts and Git commit
```

OpenCode may call local CLIs and Python APIs directly. Use SolidCraft's MCP server for SolidCraft-specific operations. Use PartCAD's `pc` CLI for package operations. Do not create a second hidden CAD source of truth.

## 5. Repository layout

Create one Git repository with this logical layout. Names may be adjusted, but the separation of source, configuration, data, tests, and documentation must remain.

```text
cad-workspace/
├── README.md
├── AGENTS.md
├── opencode.jsonc
├── partcad.yaml
├── params.yaml
├── dvc.yaml
├── Snakefile
├── pyproject.toml
├── environment.yml
├── .gitignore
├── .dvc/
├── cad/
│   ├── parts/
│   ├── assemblies/
│   ├── materials/
│   └── solidcraft/
├── scripts/
│   ├── cad/
│   ├── mesh/
│   ├── visualize/
│   ├── optimize/
│   ├── slicing/
│   └── agents/
├── config/
│   ├── printer/
│   ├── mesh/
│   └── pipeline/
├── data/
│   ├── raw/
│   ├── cad/
│   ├── meshes/
│   ├── optimization/
│   ├── renders/
│   └── gcode/
├── tests/
│   ├── test_cad.py
│   ├── test_mesh.py
│   ├── test_pipeline.py
│   └── test_agents.py
└── docs/
    ├── architecture.md
    ├── agent-tools.md
    ├── printer-profiles.md
    └── verification.md
```

Git tracks source code, `partcad.yaml`, Snakemake rules, parameter schemas, tests, and documentation. DVC tracks large binary artifacts through `.dvc` files. Never commit API keys, printer credentials, private cloud endpoints, or personal design data that must remain local.

## 6. Dependency and environment strategy

Use a reproducible environment rather than installing everything into the system Python.

### Recommended base

- Use Miniforge or another conda-compatible environment manager on the laptop.
- Create a primary environment named `cad-thin` with a supported Python 3 version.
- Pin Python packages in `pyproject.toml`, a lock file, and an exported environment file.
- Install DVC with `uv tool install dvc` or `pipx install dvc` if those options are available, or install it in the project environment.
- Install Snakemake through the current official conda, pixi, or pip instructions.
- Use the official installers for SolidCraft, Cura, and Gmsh when a Python wheel is not sufficient.

Example environment creation, to be adapted to the official current documentation:

```bash
conda create -n cad-thin python=3.11 -c conda-forge
conda activate cad-thin
python -m pip install --upgrade pip
python -m pip install cadquery partcad pyvista gmsh
python -m pip install dvc snakemake
```

Do not blindly copy this list into a production lock file. Resolve versions with the tools' official installation guides and record the resolved versions.

### Important exceptions

- **ToPy:** the project has older release and Python compatibility caveats. Put it in a separate legacy environment or container. The main `cad-thin` environment must continue to work if ToPy is absent.
- **CuraEngine:** this is not a normal pip dependency. Install Ultimaker Cura and locate its bundled CuraEngine, or build CuraEngine from source. Store the executable path and printer definition paths in a local, uncommitted configuration file.
- **SolidCraft:** use the official desktop installer or the official `solidcraft` package and `solidcraft-cli` / `uvx solidcraft mcp` flow. Verify the installed CLI before configuring OpenCode.
- **Gmsh:** use the official Gmsh distribution or its supported Python package. Verify both the CLI and `import gmsh` if Python meshing is required.

## 7. OpenCode and Mistral configuration

Follow the current [OpenCode provider documentation](https://opencode.ai/docs/providers/) and [configuration documentation](https://opencode.ai/docs/config/). Prefer `/connect` when Mistral is available in the local OpenCode catalog. If a custom OpenAI-compatible provider is needed, use the Mistral API base URL `https://api.mistral.ai/v1` and the credential environment variable `MISTRAL_API_KEY`.

A configuration template, not a secret-bearing file to commit, is:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "mistral/mistral-large-latest",
  "providers": {
    "mistral": {
      "name": "Mistral",
      "env": ["MISTRAL_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://api.mistral.ai/v1"
      },
      "models": {
        "mistral-large-latest": {
          "name": "Mistral Large"
        }
      }
    }
  }
}
```

Replace the model ID with a model available to the user's Mistral account and verify it with OpenCode's `/models` command. Do not write the API key into `opencode.jsonc`, Git, logs, or artifact manifests.

Configure SolidCraft MCP using the current [SolidCraft MCP guide](https://docs.solidcraft.io/guide/mcp.html). The standard local stdio configuration is:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "solidcraft": {
        "type": "local",
        "command": ["uvx", "solidcraft", "mcp"]
      }
    }
  }
}
```

Use headless mode for deterministic batch jobs. Use bridged desktop mode only when the user wants to watch an interactive editing session. Keep HTTP MCP servers loopback-only and authenticated.

## 8. CAD and artifact contracts

### PartCAD package

Create a `partcad.yaml` package that declares:

- Part identifiers and source scripts.
- Assembly identifiers and component occurrences.
- Material identifiers and properties.
- Parameters and parameter ranges.
- Export targets and validation tests.
- Optional renderer and documentation targets.

CadQuery scripts must be deterministic functions of their parameters. SolidCraft designs must have a reproducible export path. PartCAD remains the package index, but Git remains the source-code history.

### Artifact manifest

Every exported artifact must have a JSON or YAML manifest containing:

```yaml
artifact_id: helmet_shell
version: 1
units: mm
source_commit: <git-commit>
source_files:
  - cad/parts/helmet_shell.py
parameters:
  shell_thickness: 3.0
exported_formats:
  - step
  - 3mf
  - stl
checks:
  geometry_valid: true
  bounding_box: <record>
  volume: <record>
  watertight: <record>
checksums: <record>
```

### Exchange rules

- Use STEP for CAD-to-CAD exchange.
- Use 3MF when color, material, or advanced print metadata is needed.
- Use STL only when the receiving tool requires it.
- Use `.geo` for parametric Gmsh input and `.msh` for mesh exchange.
- Do not claim live bidirectional parametric synchronization between CadQuery, SolidCraft, and PartCAD. Synchronize through explicit exports, imports, and regenerated source code.
- Preserve assembly names and occurrences where the receiving format supports them. Recreate or verify joints and constraints after import.

## 9. Snakemake pipeline

Implement a Snakemake DAG with these stages:

1. `cad_export`: execute the selected CadQuery, PartCAD, or SolidCraft export path.
2. `geometry_check`: re-import the exported geometry and check validity, bounding box, volume, and mesh watertightness where applicable.
3. `mesh_generate`: run Gmsh with a versioned `.geo` file and mesh parameters.
4. `visualize`: use PyVista to create screenshots and a machine-readable inspection report.
5. `topology_optimize`: optional ToPy stage, disabled by default and isolated from the main environment.
6. `slice`: run CuraEngine with a versioned printer definition and material profile.
7. `package`: write checksums, copy artifacts to DVC-tracked locations, and produce a run summary.

Example workflow contract:

```yaml
stage: cad_export
inputs:
  - cad/parts/helmet_shell.py
  - params.yaml
outputs:
  - data/cad/helmet_shell.step
  - data/cad/helmet_shell.3mf
  - data/cad/helmet_shell.stl
command: python scripts/cad/export_part.py --part helmet_shell --out data/cad
```

The actual command must be implemented as a small adapter. Do not hard-code a different CLI syntax into every Snakemake rule. Keep printer-specific settings in `config/printer/`, not in CAD source code.

Use `snakemake --dry-run` and `snakemake --lint` in CI or pre-commit checks. A pipeline run must record input hashes, output hashes, tool versions, start and end times, and any skipped optional stages.

## 10. Agent tool registry

Expose a small, explicit set of tools to the LLM:

| Agent tool | Deterministic implementation | Approval required |
| --- | --- | --- |
| `cad_generate` | Write or update CadQuery source or SolidCraft commands | No for local source edits |
| `cad_validate` | Re-import geometry and run deterministic checks | No |
| `cad_export` | Produce STEP, 3MF, and STL artifacts | No |
| `mesh_generate` | Run Gmsh with resource limits | Yes for large meshes |
| `visualize` | Render with PyVista and write a report | No |
| `optimize` | Run ToPy in the isolated environment | Yes |
| `slice` | Run CuraEngine with the selected printer profile | Yes before printing |
| `pipeline_run` | Execute Snakemake targets | No for dry runs; yes for expensive runs |
| `report` | Write a human- and machine-readable run summary | No |

The agent must return a concise plan, exact file changes, commands run, validation results, artifact locations, and unresolved risks. It must not silently delete user files, install arbitrary packages, expose network services, or print credentials.

## 11. Verification and acceptance tests

Implement and run these tests before calling the environment complete:

1. **OpenCode smoke test:** start OpenCode, select the configured Mistral model, and execute a read-only repository query.
2. **CadQuery smoke test:** generate a box, export STEP and STL, re-import STEP, and verify dimensions and volume.
3. **SolidCraft smoke test:** connect through MCP, list available tools, create or inspect a simple part, and export it headlessly.
4. **PartCAD smoke test:** initialize or open a package, run the available lint/render/CLI health checks, and verify that `partcad.yaml` is parsed.
5. **Gmsh smoke test:** generate a small box mesh from a `.geo` script and read the resulting `.msh` file.
6. **PyVista smoke test:** load the mesh off-screen, produce a PNG, and write mesh statistics.
7. **CuraEngine smoke test:** slice a simple STL with a test printer profile and verify that G-code is produced.
8. **DVC smoke test:** initialize DVC, track a test artifact, and verify `dvc status` and `dvc repro` behavior.
9. **Snakemake smoke test:** dry-run the complete DAG and lint the workflow.
10. **ToPy smoke test:** only in the isolated legacy environment; record import and solver limitations.
11. **End-to-end helmet test:** generate a shell, validate it, export CAD and STL, create a small mesh, render it, and slice it with a test profile.
12. **Security test:** confirm that no API key or secret appears in Git, logs, reports, or committed configuration.

Acceptance requires a clean-clone reproduction path, pinned dependencies, passing smoke tests, a working end-to-end pipeline, and explicit documentation of optional or legacy components.

## 12. Security, privacy, and resource controls

- Mistral prompts and code may leave the laptop. Do not send confidential designs without user approval.
- Store `MISTRAL_API_KEY` in the environment or OpenCode credential store, never in the repository.
- Run OpenCode with read/write permission only inside the project workspace by default.
- Require approval for package installation, cloud execution, large meshes, optimization, and printing.
- Set timeouts and memory limits on agent-launched jobs.
- Do not expose OpenCode, SolidCraft MCP, or any workflow service on a public interface.
- Keep a Git remote and, if needed, a DVC remote for backup. Test restoration before relying on the backup.
- Review licenses before commercial use, especially for slicer, CAD, and optimization dependencies.

## 13. Implementation sequence

1. Scaffold the Git repository, folder layout, parameter schema, and documentation.
2. Install and test OpenCode with Mistral.
3. Install and test CadQuery, SolidCraft, and PartCAD.
4. Add artifact manifests and deterministic geometry checks.
5. Add DVC and the first Snakemake pipeline.
6. Add Gmsh and PyVista inspection.
7. Add Cura/CuraEngine printer profiles and headless slicing.
8. Add ToPy only as an isolated optional experiment.
9. Connect the agent tool registry and approval rules.
10. Run the full acceptance suite and write the reproduction guide.

## 14. Copy-paste builder prompt

```text
Implement the personal thin-layer agentic CAD environment specified in this document.
Use OpenCode locally with a Mistral cloud model. Build the Git, PartCAD, CadQuery,
SolidCraft, DVC, Snakemake, Gmsh, PyVista, Cura/CuraEngine, and optional isolated
ToPy components. Keep all heavy simulation out of scope. Create the repository
layout, dependency files, MCP and provider configuration templates without secrets,
CAD export adapters, deterministic validation, Snakemake pipelines, agent tools,
and acceptance tests. Do not claim geometric or physical correctness without
running the deterministic checks. Finish with a clean-clone setup guide and a
list of any tools that could not be installed or verified.
```

## 15. Official references

- [CadQuery installation](https://cadquery.readthedocs.io/en/stable/installation.html)
- [CadQuery import and export](https://cadquery.readthedocs.io/en/latest/importexport.html)
- [SolidCraft documentation](https://solidcraft.io/docs/)
- [SolidCraft MCP and CLI](https://docs.solidcraft.io/guide/mcp.html)
- [PartCAD installation](https://partcad.readthedocs.io/en/latest/installation.html)
- [PartCAD CLI](https://partcad.readthedocs.io/en/latest/cli.html)
- [OpenCode providers](https://opencode.ai/docs/providers/)
- [OpenCode configuration](https://opencode.ai/docs/config/)
- [OpenCode MCP servers](https://opencode.ai/docs/mcp-servers/)
- [DVC getting started](https://doc.dvc.org/start)
- [Snakemake installation](https://snakemake.readthedocs.io/en/v9.27.2/getting_started/installation.html)
- [ToPy repository](https://github.com/williamhunter/topy)
- [ToPy installation notes](https://github.com/williamhunter/topy/blob/master/INSTALL.md)
- [PyVista installation](https://docs.pyvista.org/getting-started/installation.html)
- [CuraEngine command-line options](https://github.com/Ultimaker/CuraEngine/wiki/Command-Line-Options)
- [Gmsh](https://gmsh.info/)