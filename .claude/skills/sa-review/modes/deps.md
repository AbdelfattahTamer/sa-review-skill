# deps: dependency audit and upgrade impact

The tools find the facts: which versions are vulnerable, outdated or out of support. You add what they cannot: where this project uses the library, and what the upgrade costs here.

**Scope.** Every npm and Maven project in the repository, as it is on disk now. This is not a review of the diff, so run it even when the branch has no changes. Section 3 of SKILL.md still applies for the project rules, and for BASE, which you need to mark what the branch itself added or changed in a `package.json` or `pom.xml` as `(new in this branch)`.

## 1. Rules for the tools

- **Nothing that changes `package.json`, a lock file or a `pom.xml`.** So no `npm audit fix`, `npm install`, `npm update` or `ng update`, and none of the `versions:` goals `set`, `update-*`, `use-*` or `commit`. Run `git status --short` before the first tool and after the last. The two must match.
- **The library list stays with the tools below.** Another scanner or website that receives the list needs the developer's yes first. Reading a public release note, advisory or migration guide is fine.
- **A tool that failed is not a clean result.** Each step says how to recognise one. Put what could not be scanned under `Not reviewed`, and give `APPROVED WITH COMMENTS` at best.
- **Send tool output to files** in `.sa-review/` and read the parts you need. A dropped connection can make Maven write a log of tens of megabytes. Set up `.sa-review/` first (SKILL.md, section 5).

Find the projects, leaving out `node_modules`. A Maven project with `<modules>` is audited once, from its root:

```bash
git ls-files "*package.json" "*pom.xml" "*build.gradle*"
```

This mode has no commands for Gradle. If there is a Gradle project, list it under `Not reviewed`.

## 2. npm

In each folder with a `package.json`:

```bash
npm audit --json > <root>/.sa-review/npm-audit.json
npm outdated --json > <root>/.sa-review/npm-outdated.json
```

- Exit code 1 is normal for both. It means that something was found.
- The audit worked only if the JSON has a `vulnerabilities` key. With `error` or `message` instead, nothing was checked: `ENOLOCK` means there is no lock file, and a connection error or 404 means that the registry was not reached or has no audit service. Do not create a lock file in the project, and do not switch to another registry on your own.
- For a yarn or pnpm lock file, use `yarn npm audit --json` or `pnpm audit --json`.

## 3. Maven

Run from the root `pom.xml`, with `./mvnw` when the project has it. Keep the quotes, which PowerShell needs. `<out>` is the full path of `.sa-review`.

**What is in use, and who brings it in.** Delete an old `tree.txt` first, because this appends:

```bash
mvn -B -ntp "org.apache.maven.plugins:maven-dependency-plugin:3.11.0:tree" "-DoutputFile=<out>/tree.txt" "-DappendOutput=true" > <out>/tree.log
```

**What is outdated:**

```bash
mvn -B -ntp "org.codehaus.mojo:versions-maven-plugin:2.26.0:display-parent-updates" "org.codehaus.mojo:versions-maven-plugin:2.26.0:display-dependency-updates" "org.codehaus.mojo:versions-maven-plugin:2.26.0:display-property-updates" "-DprocessDependencyManagementTransitive=false" > <out>/versions.log
```

With Maven older than 3.9, use `2.21.0` and ignore the milestone and release candidate versions that it lists.

This can end in `BUILD SUCCESS` without having reached the repository. If the log has `Could not transfer`, the version check is incomplete.

**What is vulnerable.** Use what the team already runs, with its own settings. Look in the project rules, in `pom.xml` (`dependency-check-maven`, `ossindex-maven-plugin`, `clm-maven-plugin`) and in the CI file (`trivy`, `osv-scanner`, `dependency-check`). If that tool uploads results to a server, ask first.

If the team has none, use OWASP Dependency-Check. It downloads the public CVE list and compares on this machine, so the library list is not sent anywhere. It needs Java 11 and Maven 3.8.1 or later. Set the environment variable `DO_NOT_TRACK=true` for it, which turns off its own usage statistics.

```bash
mvn -B -ntp "org.owasp:dependency-check-maven:13.1.0:aggregate" "-Dformats=HTML,JSON" "-Dodc.outputDirectory=<out>/dependency-check" "-DossIndexAnalyzerEnabled=false" "-DcentralAnalyzerEnabled=false" "-DnodeAuditAnalyzerEnabled=false" <CVE source> > <out>/dependency-check.log
```

| CVE source | When |
|---|---|
| `"-DnvdApiKeyEnvironmentVariable=NVD_API_KEY"` | That environment variable is set. Check that it exists without printing it. |
| `"-DnvdDatafeedUrl=https://dependency-check.github.io/DependencyCheck_Builder/nvd_cache/nvdcve-{0}.json.gz"` | There is no key. This is the Dependency-Check project's own public copy. |

- Tell the developer that the first run downloads the CVE list and can take several minutes, then run it in the background. Later runs reuse the list.
- If the connection drops, run the same command again. The download starts over. After three failed tries, stop and report the scan as not done.
- If only `www.cisa.gov` cannot be reached, add `"-DknownExploitedEnabled=false"`. The report then does not mark CVEs that are known to be exploited, so say so.
- `Existing update in progress; waiting` with no other scan running means that an earlier run was killed. Tell the developer which `odc.update.lock` file the log names, and ask before you delete it.
- In a multi-module project, `could not be resolved at this point of the build` names the project's own modules. That is harmless as long as the libraries in `tree.txt` are in the report.

**A failed scan still writes a normal-looking report that lists no vulnerabilities.** So the scan counts only when all of these are true: the log says `BUILD SUCCESS`, and in the JSON report `projectInfo.reportDate` is from this run, `scanInfo` has no `analysisExceptions`, `scanInfo.dataSource` is not empty, and `dependencies` is not empty.

Dependency-Check matches by name, so some matches are wrong. Before you report a CVE, confirm that its product is this library and that its version range covers the version in `tree.txt`. Name the ones you dropped in the summary.

**Support dates.** For Spring Boot, take the version from `tree.txt` (`org.springframework.boot:spring-boot`), because a company parent hides it in the `pom.xml`. Support end dates are at `https://api.spring.io/projects/spring-boot/generations`, and for Angular at `https://angular.dev/reference/releases`. If you cannot reach a page, say that the date was not checked.

## 4. Work out the impact

For each vulnerable, outdated or unsupported library:

1. **Where it is used.** Search the code for its imports (`org.apache.commons.text`, `from 'lodash'`), and its configuration and XML. For one that comes in through another library, name the direct dependency that brings it in.
2. **Whether the risk is real here.** Does the project call the affected function, or handle untrusted input with it? Quote the line that proves it, or say that no call was found.
3. **No use at all.** Suggest removing it instead of upgrading. Some libraries work without an import: starters, JDBC drivers, migration tools, annotation processors and logging backends.
4. **The target.** Give the smallest version that fixes the problem, and the newest supported one when that is different. Say whether each is a patch, minor or major step.
5. **What breaks.** Read the migration guide for a major step, then search this code for what the guide removes. Report the hits, not the guide.

| Major step | Search this project for |
|---|---|
| Spring Boot 2 to 3 (go to 2.7 first) | `javax.persistence`, `javax.servlet`, `javax.validation`, `WebSecurityConfigurerAdapter`, `antMatchers`, `spring.redis.`, `spring.factories`, Java below 17 |
| Spring Boot 3 to 4 (go to 3.5 first) | `@MockBean`, `@SpyBean`, `com.fasterxml.jackson` (Jackson 3 moves to `tools.jackson`), Undertow, renamed starters such as `spring-boot-starter-web`, anything deprecated in 3.x |
| Angular, one major at a time | Libraries whose `peerDependencies` stop at the old major, and the Node, TypeScript and RxJS versions the new one needs |

**Versions that Spring Boot manages.** A library with no version in the `pom.xml` gets it from Spring Boot. The fix is a newer Spring Boot, not a version on that library. Where that has to wait, the stopgap is the matching version property, such as `<tomcat.version>`. It works with the `spring-boot-starter-parent` parent. A project that imports the `spring-boot-dependencies` BOM needs a `dependencyManagement` entry above the BOM instead.

## 5. Write it

One finding per upgrade, not per CVE: everything that one Spring Boot or Angular upgrade fixes is one finding.

```markdown
### [HIGH] commons-example 1.2 → 1.4 (minor) — backend/pom.xml:14
Risk: CVE-0000-00000 lets a crafted template run code. ClaimExport.java:31 passes user input to it.
Used in: backend/src/main/java/.../ClaimExport.java:31, ReportMailer.java:12 (2 files).
Upgrade: `Foo.bar()` was removed. Files to change: pom.xml, ClaimExport.java.
Recommendation: ...
```

The line is where the version is set. For a library that comes in through another, it is the line of the direct dependency or the parent.

| Severity | When |
|---|---|
| CRITICAL | A critical advisory, and this project reaches the affected code |
| HIGH | A high or critical advisory in a library that the running application uses, directly or through a framework |
| MEDIUM | A moderate advisory, a high or critical one in a build or test tool or in a library that nothing uses, or a framework version that no longer gets security fixes |
| LOW / INFO | A low advisory |

Libraries that are only outdated are not findings. List them in one table at the end of Technical Findings, under `### Outdated, no known vulnerability`: library, version now, newest version, size of the step.

End the summary with: `Limits: a scan knows only published vulnerabilities, so "none found" does not mean "none exist". Nothing was upgraded or compiled to test an upgrade.`

When you reply to the developer, name the upgrade to do first and why.
