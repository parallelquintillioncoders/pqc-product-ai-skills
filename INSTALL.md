# Install PQC Product AI Skills

## One-command installation

Requires **Node.js 22.20 or later**.

Install all product skills directly from the renamed GitHub repository:

```bash
npx skills add parallelquintillioncoders/pqc-product-ai-skills --all
```

The `--all` flag installs every discoverable skill in this repository to all agents supported by the Skills CLI, without interactive skill/agent selection. By default, installation is project-scoped, so the skills are available to the current project.

## Global installation

To make the skills available across projects, add `-g`:

```bash
npx skills add parallelquintillioncoders/pqc-product-ai-skills --all -g
```

The global command uses the same current repository path.

## Preview before installing

List the skills the CLI discovers:

```bash
npx skills add parallelquintillioncoders/pqc-product-ai-skills --list
```

## Verify installation

```bash
npx skills list
```

## Install only selected skills

For example, install the product discovery and research methodology skills:

```bash
npx skills add parallelquintillioncoders/pqc-product-ai-skills --skill 01-product-discovery --skill 15-research-methodology-and-evidence-synthesis
```

The CLI discovers skills from the repository's `skills/<skill-name>/SKILL.md` folders. The human documentation (README and MODULE-OVERVIEW) explains the library; the detailed `SKILL.md` files are the agent instructions.

## Official CLI references

- [Skills CLI quick start and requirements](https://github.com/vercel-labs/skills)
- [Skills CLI command reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
- [Skills CLI installation guide](https://vercel.com/docs/agent-resources/skills)
