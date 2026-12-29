# sa-review

A Claude Code skill that gives you a Solution Architect review when you ask for one. You choose the check, and it writes a Markdown report. It never runs by itself and never edits your source code.

| Command | Who | What it does |
|---|---|---|
| `/sa-review tech` | Developer | Technical review of the current branch |
| `/sa-review business [work item link or ID]` | Developer | Checks the branch against the Azure DevOps work item |
| `/sa-review security` | Developer | Deep security pass, from the endpoint to the query |
| `/sa-review perf` | Developer | Deep performance pass. Ask for a k6 or JMeter script if you want one. |
| `/sa-review deps` | Developer | Dependency audit and upgrade impact, for npm and Maven |
| `/sa-review mr <MR link>` | Senior reviewer | Reviews a GitLab merge request, then posts only the points you pick |

`/sa-review` alone lists the modes.

The branch reviews compare your branch with the default branch, and include changes you have not committed yet. Reports are saved in `.sa-review/` in the project, which is kept out of git.

## Install

Once per developer. It then works in every repository.

**Windows (PowerShell)**

```powershell
git clone https://github.com/AbdelfattahTamer/sa-review-skill
$dest = "$HOME\.claude\skills\sa-review"
if (Test-Path $dest) { Remove-Item $dest -Recurse -Force }
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item sa-review-skill\.claude\skills\sa-review $dest -Recurse
```

**macOS, Linux, Git Bash**

```bash
git clone https://github.com/AbdelfattahTamer/sa-review-skill
mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/sa-review
cp -r sa-review-skill/.claude/skills/sa-review ~/.claude/skills/
```

Start a new Claude Code session and type `/sa-review`.

To update, run `git pull` in `sa-review-skill` and repeat the copy. To share it through one project instead, commit the `sa-review` folder under that project's `.claude/skills/`.

## What each mode needs

| Mode | Needs |
|---|---|
| All | Claude Code and git |
| `business`, and `mr` when a work item is linked | An MCP server named `azure-devops` |
| `mr` | `glab` signed in to your GitLab (`glab auth login --hostname <your GitLab host>`), and a local clone of the project |
| `deps` | `npm` for frontend projects. Java 11 or later and Maven 3.8.1 or later, or the project's `mvnw`, for backend projects. Gradle is not covered. |

The skill uses your own sign-ins and never asks for a token in the chat. Its commands follow the permission mode of your Claude Code session. If you want to approve each one, for example before `mr` posts comments, press Shift+Tab until the status bar shows `manual mode on`.

If you do not have the `azure-devops` server yet, use an Azure DevOps token with only the **Work Items (Read)** scope. Keep it in the user environment variable `AZURE_DEVOPS_PAT` and out of any file in a repository, then open a new terminal and start Claude Code from there. This registers [@tiberriver256/mcp-server-azure-devops](https://www.npmjs.com/package/@tiberriver256/mcp-server-azure-devops), which reads that variable and needs Node.js 24 or later:

```bash
claude mcp add azure-devops --scope user --transport stdio --env "AZURE_DEVOPS_ORG_URL=https://<server>/<collection>" --env "AZURE_DEVOPS_AUTH_METHOD=pat" --env "AZURE_DEVOPS_DEFAULT_PROJECT=<project>" -- npx -y @tiberriver256/mcp-server-azure-devops
```

On Windows, run it in PowerShell, not in Git Bash, and write `'--' cmd /c npx` in place of `-- npx`. Keep the quotes: PowerShell can drop a bare `--`.

### Vulnerability scan for Java

`deps` uses the scanner your project already has in its `pom.xml` or CI file. If there is none, it runs [OWASP Dependency-Check](https://dependency-check.github.io/DependencyCheck/), which compares your libraries with the public CVE list on your own machine.

- The first run downloads that list into your Maven repository folder. It took about 8 minutes in our test and needs about 1 GB of disk space while it loads, then about 270 MB. Later runs reuse it.
- It needs no key: without one, the list comes from the Dependency-Check project's public copy. If you have an [NVD API key](https://nvd.nist.gov/developers/request-an-api-key), put it in the `NVD_API_KEY` environment variable and it is used instead.
- If your network blocks these downloads, the report says that the scan did not run. Name your internal mirror or scanner in the project rules below.

## Project rules

A team can add its own conventions and accepted exceptions in `.claude/sa-review.md` on the default branch, for example "this repository has no unit tests by design". They override the checklists. The skill reads them from the default branch, so a branch cannot relax its own review.

## Limits

- It reads code. It does not run or measure your application, and it is not a penetration test or a replacement for SAST or Sonar.
- It reports. To fix a finding, ask Claude separately after you have read the report.
- `mr` mode does not approve, merge or resolve anything.

## Layout

```
.claude/skills/sa-review/
  SKILL.md        mode selection, ground rules, scope, report format
  modes/          one file per mode, read only when that mode runs
  checklists/     frontend (Angular), backend (Spring Boot), integration
```
