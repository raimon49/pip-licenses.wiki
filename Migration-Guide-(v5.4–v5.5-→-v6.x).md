# Migration Guide (v5.4–v5.5 → v6.x)

**Status:** Live; still subject to change (Feedback and questions via GHI-#349)
**Scope:** Migration from the v5 series to the v6 series  
**Reference snapshot:** `v6.0.0`
**Audience:** Users of the `pip-licenses` command-line tool and contributors maintaining integrations/forks

---

> [!TIP]
> **Looking for Known Bugs?**
> There are [![Known Confirmed Bugs](https://img.shields.io/github/issues/raimon49/pip-licenses/bug?label=Known%20Confirmed%20Bugs)](https://github.com/raimon49/pip-licenses/issues?q=is%3Aissue+state%3Aopen+%28type%3ABug+OR+label%3Abug%29)

---

## Table of Contents

- [Quick Start](#quick-start)
- [What's New in v6](#whats-new-in-v6)
  - [Metadata and license reporting](#metadata-and-license-reporting)
  - [Implementation overview](#implementation-overview)
- [CLI migration overview](#cli-migration-overview)
  - [Option naming convention](#option-naming-convention)
  - [Options available in `v6.0.0b14`](#options-available-in-v600b14)
  - [Compatibility options](#compatibility-options)
  - [Planned options and behavior](#planned-options-and-behavior)
  - [License and other files](#license-and-other-files)
  - [Output compatibility](#output-compatibility)
- [Breaking and behavioral changes](#breaking-and-behavioral-changes)
  - [Exit statuses](#exit-statuses)
  - [Configuration values](#configuration-values)
- [Deprecations and tentative migration plan](#deprecations-and-tentative-migration-plan)
- [Migration scenarios](#migration-scenarios)
  - [Basic CLI usage](#basic-cli-usage)
  - [License compliance checks](#license-compliance-checks)
  - [Using exit statuses in scripts](#using-exit-statuses-in-scripts)
  - [Consuming report output](#consuming-report-output)
  - [Programmatic use](#programmatic-use)
- [Troubleshooting](#troubleshooting)
- [Support and release notes](#support-and-release-notes)
- [Contributor guidance](#contributor-guidance)

---

## Quick Start

Basic listing and formatting commands may continue to work without changes.
Review the migration sections below if you use options for system packages,
license verification, descriptions or versions, or license/notice-file output.

```bash
# Upgrade pip-licenses
python -m pip install --upgrade pip-licenses

# Check the installed version and available options
pip-licenses --version
pip-licenses --help

# A basic report
pip-licenses --format=json --output-file=licenses.json
```

If you use `pip-licenses` from Python code, see
[Programmatic use](#programmatic-use). The project does not currently support
a public Python API.

---

## What's New in v6

### Metadata and license reporting

The v6 series expands license reporting around newer package metadata,
including Core Metadata 2.4 license expressions and metadata-declared license
files. It also improves support for packages that provide more than one
license file.

The `--from` option selects the source used to obtain license information.
In `v6.0.0b14`, the parser accepts:

- `meta`
- `classifier`
- `expression`
- `mixed`
- `all`

`--from=all` produces a more detailed report with separate fields for license
metadata, classifiers, and expressions. This can change the report columns
and the license values compared with a v5 report.

License expressions are metadata values. Do not assume that `pip-licenses`
evaluates an expression as a policy decision. Use the verification options
described in [License compliance checks](#license-compliance-checks) for the
checks supported by your installed version.

### Implementation overview

The v5 implementation was primarily organized in a single `piplicenses.py`
file. The v6 development branch reorganizes the code into packages for the
CLI, core package discovery and metadata handling, output, and shared
configuration.

**Implementation overview; internal modules may change.** This package layout
is provided for context only. It does not define a supported public Python API
or guarantee that internal module paths will remain stable.

---

## CLI migration overview

This section summarizes the command-line changes visible in the
`v6.0.0b14` development snapshot. The detailed compatibility and release plan
remains tentative.

### Option naming convention

Many v6 Boolean options use paired forms:

- `--with-*` enables or includes a field or category.
- `--without-*` disables or omits it.
- File-related options may add `-files` to refer to file contents or `-paths`
  to refer to file paths.
- Broad `--with-files` / `--without-files` and
  `--with-paths` / `--without-paths` options provide broader controls;
  category-specific forms provide more targeted control.

For example:

```bash
pip-licenses --with-authors
pip-licenses --without-authors
pip-licenses --with-license-files --with-license-paths
```

This naming convention describes the CLI’s direction; it does not mean every
possible combination is valid or every proposed option is implemented in every
release. Check the help output for the exact version you are running.

Configuration keys and Python attributes may not use exactly the same names
as CLI options. Do not infer a supported configuration key from a CLI flag or
an internal implementation name.

### Options available in `v6.0.0b14`

The following options are present in the `dev-v6.0` parser as of the
`v6.0.0b14` snapshot. This is a brief migration-oriented inventory, not a
substitute for the installed command’s `--help` output.

#### Scope and package selection

| Option | Purpose |
|---|---|
| `--python PATH` | Search packages using the selected Python executable’s `sys.path`. |
| `--from SOURCE` | Select the license-information source: `meta`, `classifier`, `expression`, `mixed`, or `all`. |
| `--include-system` | Include system/tool packages. |
| `--ignore-system` | Omit system packages; this is the default behavior in the v6 parser. |
| `--packages PKG...` | Limit the report to selected packages. May be used more than once. |
| `--ignore-packages PKG...` | Exclude selected packages. May be used more than once. |

The old `--with-system` option is also accepted in the v6.0 compatibility
path; see [Compatibility options](#compatibility-options).

#### Verification

| Option | Purpose |
|---|---|
| `--fail-on LICENSE...` | Fail when a package has a matching license. |
| `--allow-only LICENSE...` | Fail when a package has no license matching the allowed list. |
| `--warn-on LICENSE...` | Report matching package licenses to standard error without failing. |
| `--partial-match` | Enable substring matching for verification options. |
| `--simple-match` | Disable substring matching; select simpler, non-partial matching. |

License names are matched case-insensitively. Verification lists can be
supplied as multiple arguments and may also use semicolon-separated values.
See [Configuration values](#configuration-values) for compatibility details.

#### Formatting and report modes

| Option | Purpose |
|---|---|
| `--format STYLE` | Select `plain`, `plain-vertical`, `markdown`, `rst`, `confluence`, `html`, `json`, `json-license-finder`, or `csv`. |
| `--order COLUMN` | Select the sort column, such as `name`, `license`, `author`, `maintainer`, `url`, or `count`. |
| `--summary` | Report package counts by license instead of listing packages. |
| `--output-file PATH` | Write the report to a file instead of the normal report stream. |
| `--with-authors` / `--without-authors` | Include or omit author output. |
| `--with-maintainers` / `--without-maintainers` | Include or omit maintainer output. |
| `--with-urls` / `--without-urls` | Include or omit URL output. |
| `--with-descriptions` / `--without-descriptions` | Include or omit package descriptions. |
| `--with-versions` / `--without-versions` | Include or omit package versions. |

The v6.0 compatibility path also accepts some earlier singular or negative
forms, including `--with-description` and `--no-version`. These will eventually be phased out.

> [!NOTE]
> :construction: Many outputs (especially the JSON format) have transitioned from `string` to `array` (e.g., list of strings). There are plans to add _versioned_ output schemas eventually, but for now many outputs are still migrating from fixed string to _zero or more strings_ (exact types depends somewhat on format). See [JSON Author Values](#json-author-values) for migration tips.

#### File and path controls

The v6 parser provides paired file and path controls, including broad controls
and category-specific controls:

| Option family | Purpose |
|---|---|
| `--with-files` / `--without-files` | Broadly enable or suppress file-content output. |
| `--with-paths` / `--without-paths` | Broadly enable or suppress file-path output. |
| `--with-license-files` / `--without-license-files` | Control license-file contents. |
| `--with-license-paths` / `--without-license-paths` | Control license-file paths. |
| `--with-notices` / `--without-notices` | Control NOTICE-related output. |
| `--with-notice-files` / `--without-notice-files` | Control NOTICE-file contents. |
| `--with-notice-paths` / `--without-notice-paths` | Control NOTICE-file paths. |
| `--with-other-files` / `--without-other-files` | Control additional file contents from non-metadata sources. |
| `--with-other-paths` / `--without-other-paths` | Control paths for additional files. |
| `--with-authors-files` / `--without-authors-files` | Control author-related file contents. |
| `--with-authors-paths` / `--without-authors-paths` | Control paths for author-related files. |
| `--with-attribution-files` / `--without-attribution-files` | Control attribution-related file contents. |
| `--with-attribution-paths` / `--without-attribution-paths` | Control paths for attribution-related files. |
| `--with-legacy-files` / `--without-legacy-files` | Control heuristic legacy license-file contents. |
| `--with-legacy-paths` / `--without-legacy-paths` | Control paths for heuristic legacy files. |

These options are subject to validation rules and output-format support.
Consult `pip-licenses --help` and test the precise combinations used in your
workflow.

### Compatibility options

The `v6.0.0b14` development snapshot accepts several legacy CLI names to
reduce unnecessary disruption during the transition. They are compatibility
forms, not the preferred names for new scripts.

| Legacy option | Preferred direction | Snapshot note |
|---|---|---|
| `--with-system` | `--include-system` or `--ignore-system` | Retained for compatibility and marked deprecated in the v6 parser. |
| `--no-version` | `--without-versions` | Retained as a compatibility form. |
| `--with-description` | `--with-descriptions` | Retained as a deprecated singular alias. |
| `--with-license-file` | `--with-license-files` | Singular legacy form remains accepted in the v6.0 path. |
| `-l` | `--with-license-files` | The short form remains compatible in the snapshot; its planned migration is described below. |
| `--no-license-path` | `--without-license-paths` | Retained in the v6.0 compatibility path. |
| `--no-file-paths` | `--without-paths` | Retained in the v6.0 compatibility path; its behavior is transitional. |
| `--with-notice-file` | `--with-notices`, with path options as needed | Retained for limited compatibility; do not assume it is equivalent to the plural options. |

Use the preferred direction for new command lines, but verify the exact
behavior of each option in the release you deploy. In particular, legacy
single-file and path-suppression flags may not produce the same output as the
newer, more granular options.

### Planned options and behavior

The following items are **planned or otherwise not available as working
options in `v6.0.0b14`**. The plans below are tentative for this discussion;
they are not release commitments.

| Planned item | Current status and note |
|---|---|
| `--without-names` | Not wired up in the `v6.0.0b14` snapshot. Do not use or document it as a working option for that version. |
| `--allow-packages` | Gated for a later version in the development branch; not an available `v6.0.0b14` option. |
| A CLI option named `--global-files` or `--global-paths` | These names appear in internal design/configuration work, but are not the public CLI spellings in this snapshot. The CLI uses the broad `--with-files` / `--without-files` and `--with-paths` / `--without-paths` forms. |
| `--without-paths` becoming the default | A proposed later behavior change. It is not the default migration rule to assume for `v6.0.0b14`; set paths explicitly when report consumers depend on them. |

Future-facing comments in source code and test-only version checks are not
evidence that an option is implemented or that a release date is settled.
Availability should be confirmed against the release’s parser, help output,
tests, and release notes.

### License and other files

The v5 single-file model is being expanded to distinguish file contents from
paths and to support multiple matching files.

- `--with-license-files` requests license-file content.
- `--with-license-paths` requests the paths of license files.
- `--with-notices` requests NOTICE-related content when provided by packages.
  Combine it with a path option when paths are required.
- `--with-other-files` requests additional results from non-metadata sources,
  including heuristic matching. This is an extra-effort category and can
  include results that are not declared in Core Metadata.
- Broad file/path controls and category-specific controls may be combined,
  subject to the parser’s validation rules and the selected output format.

The v6 implementation can obtain license-file names from package metadata and
can also search installed package files using heuristic patterns. Heuristic
results should not be treated as equivalent to an authoritative metadata
declaration. Review the report and its source when using it for compliance or
attribution workflows.

**Tentative migration plan for legacy single-file options:**

- `-l` is expected to move to plural license-file behavior in a later v6
  release, with the current plan targeting v6.1.
- The timing for warnings or rewiring of `--with-license-file` remains
  dependent on feedback after v6.1. The tentative plan is to rewire it before
  v7.0.
- `--with-notice-file` is retained for limited compatibility while notice
  content and path selection move toward the newer, more granular controls.
- The exact default for paths and the timing of any default change remain
  tentative.

These plans are intentionally left unresolved for this draft. Confirm the
release plan before publishing dates, guarantees, or removal statements.

### Output compatibility

The default report remains a package listing, but opt-in output may change
in ways that affect downstream consumers:

- `--from=all` adds separate license-source fields.
- License and notice file results can contain multiple values rather than a
  single file or text value.
- JSON and plain-vertical output can represent multi-value fields as lists.
  Other formats may render those values differently.
- HTML output includes table sections and table attributes, and can render
  multi-value fields using list markup.
- License expressions and metadata values may differ from classifier-derived
  names or v5 output.

If a script parses `pip-licenses` output, compare representative v5 and v6
reports and update its assumptions about columns, field names, value types,
and path defaults.

---

## Breaking and behavioral changes

### Exit statuses

The v6.0.0b14 code uses exit statuses for success, compliance failures, and
some command errors. The exact tool-specific contract is still subject to
release verification.

For migration purposes:

- Treat `0` as success.
- A failed `--fail-on` or `--allow-only` compliance check uses status `1` in
  the current implementation.
- Command-line usage errors are reported by the argument parser.
- Do not assume that every error has a unique POSIX status or that generic
  shell statuses such as `125`, `126`, and `127` are statuses emitted by
  `pip-licenses` itself.

See [Using exit statuses in scripts](#using-exit-statuses-in-scripts) for
examples. Confirm the final status behavior against the release you deploy.

### Configuration values

The v6 configuration implementation normalizes several list-like values,
including package selections and verification inputs. It also retains parsing
support for legacy semicolon-delimited values.

For example, a legacy configuration value such as:

```toml
[tool.pip-licenses]
fail-on = "GPL;AGPL"
```

may continue to be accepted, while the v6 parser can also accept repeated or
list-style inputs. Escaped delimiters and serialized values have compatibility
handling in the development branch. If your automation constructs these
values programmatically, test the exact input form against the target release
rather than assuming every string/list representation is interchangeable.

---

## Deprecations and tentative migration plan

The `dev-v6.0` branch contains both active compatibility behavior and plans
for later releases. The following is a **tentative plan**, not a finalized
support or removal schedule.

| Release stage | Tentative migration approach |
|---|---|
| `v6.0.0b14` | Retain selected legacy names for compatibility while introducing more explicit paired and plural options. Some old configuration attributes may be deprecated or mapped to newer attributes. |
| Later v6 releases | Consider warnings, behavior changes, and removal on an option-by-option basis. The plan for `-l`, `--with-license-file`, notice options, and path defaults remains subject to confirmation. |
| `v7.0` | The current tentative plan is to complete the legacy single-file migration before v7.0; exact scope and timing are undecided. |

Do not treat source comments, release-version conditionals, or test guards as
a complete deprecation schedule. Before publishing a release timeline, confirm
that the plan agrees across the CLI help, tests, changelog, and release notes.

### Python compatibility shims

Some legacy package-level imports and configuration names are retained in the
v6.0 development path. The branch indicates different compatibility windows
for different symbols; for example, some sorting-helper exports have a
narrower intended window than other package-level compatibility exports.

These are internal Python compatibility measures, not CLI options and not a
supported public API. See [Programmatic use](#programmatic-use).

---

## Migration scenarios

### Basic CLI usage

**Scenario:** You use `pip-licenses` to print a basic report.

**Migration:** Basic invocations may continue to work. Review the available
options if you depend on system-package inclusion, file output, report columns,
or exact license values.

```bash
# Basic report
pip-licenses

# More detailed source report
pip-licenses --from=all
```

### License compliance checks

**Scenario:** You use `--fail-on` or `--allow-only` in a developer workflow or
CI pipeline.

`--fail-on` rejects matching licenses. `--allow-only` rejects packages whose
reported license does not match the allowed list. `--warn-on` reports matching
licenses without failing the run.

```bash
# Fail when a matching license is found
pip-licenses --fail-on="GPL;AGPL"

# Require licenses from an allowed list
pip-licenses --allow-only="MIT;Apache-2.0;BSD-3-Clause"

# Report a license for review without failing the run
pip-licenses --warn-on="Python Software Foundation License"
```

License expressions may contain multiple license identifiers or an operator
such as `OR`. Confirm how your target version reports and matches the
expression, and make sure your allow/fail policy matches your organization’s
compliance requirements.

### Using exit statuses in scripts

You can capture `$?` when you need to inspect or pass along the command’s
status. Capture it immediately after the command:

```bash
pip-licenses --fail-on="GPL"
status=$?

printf 'pip-licenses exited with status %s\n' "$status"
```

For control flow, an `if` statement is another option. The `else` branch can
capture the command status before running another command:

```bash
if pip-licenses --fail-on="GPL"; then
    echo "The check passed."
else
    status=$?
    if [ "$status" -eq 1 ]; then
        echo "The check found a compliance failure."
    else
        printf 'The command failed with status %s\n' "$status"
    fi
fi
```

The examples above intentionally do not use `set -e`: a shell configured to
exit on a non-zero status may stop before code that inspects the status.
Confirm which status values the release you use assigns to compliance failures
and other errors.

### Consuming report output

**Scenario:** A downstream script reads JSON, CSV, HTML, or another report
format.

**Migration:** Compare sample reports from v5 and the exact v6 release you
intend to deploy. Check for:

- Additional license-source columns when using `--from=all`.
- Multiple file names or file texts where the old workflow expected one.
- List values in JSON or plain-vertical output.
- Updated HTML table structure and attributes.
- Differences between metadata expressions, classifiers, and older license
  labels.
- Changes to whether paths are included.
- un-guarded metadata values with special meaning to the downstream behavior (e.g., scripts in HTML, formulas in CSV, etc.)

If downstream behavior depends on a field, select its file/path options
explicitly where supported and add a regression test for the expected report
shape.

> [!TIP]
> ## JSON `Author` values
>
> In v6.0.1, the `Author` field in JSON output changed from a string to a list of strings. A field with one author is still represented as a list, so consumers that call string methods such as `.strip()` directly on `Author` may need to be updated.
>
> For example, code that expects a string:
>
> ```python
> author = package["Author"].strip()
> ```
>
> can fail when `Author` is a list. If your workflow needs a single display string, normalize the value first and then process each author:
>
> ```python
> import json
>
> from piplicenses.output.tables import _handle_multiple_value_field
>
> with open("licenses.json", encoding="utf-8") as file:
>     packages = json.load(file)
>
> for package in packages:
>     raw_authors = package.get("Author", [])
>
>     # Accept both the v6 list form and a legacy string value.
>     if isinstance(raw_authors, str):
>         raw_authors = [raw_authors]
>
>     # Use a plural key so the helper returns a list.
>     normalized = _handle_multiple_value_field("authors", iter(raw_authors))
>     authors = normalized if isinstance(normalized, list) else [normalized]
>
>     author_text = ", ".join(
>         author.strip() for author in authors if author.strip()
>     )
>     print(author_text)
> ```
>
> `_handle_multiple_value_field` is an internal helper, not a supported public API, and its behavior or location may change. It currently normalizes plural fields to lists (and sorts their values); an empty plural field falls back to `["UNKNOWN"]`. The helper determines whether a field is plural from its key, so pass a plural name such as `"authors"`, not the JSON key `"Author"`.
>
> If your integration requires a long-term compatibility guarantee, keep the normalization in your own adapter rather than depending on this private helper. In either case, treat multi-value fields as collections and apply string operations to their individual values—not to the collection itself.

### Programmatic use

The project’s official position is that using `pip-licenses` as a Python
library is not supported while the API work in
[#81](https://github.com/raimon49/pip-licenses/issues/81) remains unresolved.

At the same time, users and forks are known to import or call internal
components. During v6 modularization, efforts have been made to avoid
unnecessary breakage for those existing uses where practical. The v6.0
development branch retains or maps some legacy imports and configuration names
for compatibility.

These measures are transitional, not a promise that internal imports,
configuration fields, or call patterns are stable. If you rely on programmatic
use, treat any migration examples as release-specific guidance, test against
the exact version you deploy, and follow #81 for the status of a future
supported API.

---

## Troubleshooting

### An option is rejected or absent from `--help`

**Cause:** The option may have been introduced after the version installed,
may be planned but not wired up, or may use a different v6 spelling.

**Resolution:** Check the installed version and its help output. Do not infer
availability from an internal configuration field or a comment in the
development branch.

```bash
pip-licenses --version
pip-licenses --help
```

### A report has different columns or values after upgrading

**Cause:** The selected license source, metadata available in the installed
packages, or file/path options may have changed the report.

**Resolution:** Compare the same package set with the same `--from` value and
explicit file/path options. If using `--from=all`, expect additional
source-specific fields.

### A legacy option still works but is marked deprecated

**Cause:** The v6 compatibility path accepts the old option while directing
users to a newer name or behavior.

**Resolution:** Migrate to the preferred form in new scripts, but check the
release notes before assuming a warning or removal date.

### Output-file handling differs from expectations

**Cause:** The output path may be invalid, unwritable, or handled differently
by the specific release.

**Resolution:** Test the output path in the same environment as the command.
The v6 development code normalizes output-file values defensively, but
programmatic path-like values are not a supported API guarantee.

---

## Support and release notes

This guide is a working document for the v6 series; it does not establish a
long-term support policy or a finalized v6 deprecation schedule.

The v6 release plan, including any LTS or break-fix release, remains to be
decided. Do not interpret this guide as a commitment to support a particular v5 or v6 release until a
specified **date**.

For release-specific behavior, consult:

- The installed command’s `pip-licenses --help` output.
- The [CHANGELOG](../CHANGELOG.md) and release notes.
- The [GitHub issue tracker](https://github.com/raimon49/pip-licenses/issues).
- [GHI-81](https://github.com/raimon49/pip-licenses/issues/81) for the
  status of a supported Python API.
- [GHI-349](https://github.com/raimon49/pip-licenses/issues/349) for the
  status of this document.


See also
- [GHI-462](https://github.com/raimon49/pip-licenses/issues/462) (Q&A about complex `Requires-Python` metadata in 6.0.0)
- [GHI-490](https://github.com/raimon49/pip-licenses/issues/462) (user-reports about un-guarded interactions between CSV and downstream parsing)

---

## Contributor guidance

When adding or changing CLI options:

- Follow the paired `--with-*` / `--without-*` naming pattern where it fits
  the behavior.
- For file output, distinguish contents (`-files`) from paths (`-paths`) when
  those are independently controllable.
- Use category-specific options for narrow control and broad options only for
  genuinely broad behavior.
- Keep the help text, parser behavior, configuration mapping, tests,
  changelog, and migration guide consistent.
- Mark options as **available**, **compatibility**, or **planned—not available**
  for each release snapshot being documented.
- Do not describe an internal configuration field or a comment-only plan as a
  user-facing CLI option.
