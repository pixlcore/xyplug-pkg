<p align="center"><img src="https://raw.githubusercontent.com/pixlcore/xyplug-pkg/refs/heads/main/logo.png" height="160" alt="Package Manager"/></p>
<h1 align="center">Package Manager</h1>

Manage all your system packages using the excellent [meta-package-manager](https://github.com/kdeldycke/meta-package-manager) project. This Event Plugin can report on outdated packages, generate package inventory reports, create SBOM files, install or remove packages, perform upgrades, back up package state, restore package state, and assemble combined upgrade reports across multiple servers.

This is a [xyOps](https://xyops.io) Event Plugin packaged as a pure Node.js marketplace plugin. It is designed to be attached to a scheduled Event and run nightly or weekly, so you can keep visibility into package drift and optionally automate upgrades.

## Features

- Pure Node.js marketplace plugin
- Supports two runtime launch methods for `meta-package-manager`: precompiled binary or `uvx`
- Supports reporting, e-mail notifications, and actual package upgrades
- Works across many different package managers on Linux, macOS, BSD, and Windows
- Can generate SBOM files in SPDX or CycloneDX formats
- Can back up package state to TOML and restore from a TOML backup
- Can aggregate outdated-package reports from multiple servers into one combined report

## Requirements

- One or more supported package managers installed on the target server
- Sufficient OS privileges for the operation you want to perform

Notes:

- If you use the precompiled binary launcher, the job runner needs network access to GitHub Releases on first run, so the plugin can download the standalone `meta-package-manager` binary.
- If you use the `uvx` launcher, `uvx` must already be installed and available on every target server where the plugin will run.
- MPM 8.3.0 requires Python 3.11 or newer when using `UVX`.  By default, uv can download a compatible Python runtime if needed.  If Python downloads are disabled or the server is offline, make sure a compatible runtime is already available.  The `Binary` launcher includes its own Python runtime.
- Read-only tools such as reports and SBOM generation usually work with normal user permissions.
- Mutating tools such as install, upgrade, remove, and restore may require administrator or root privileges, depending on the package manager.
- When the job runner is already root, the plugin passes `--no-sudo` to MPM so package managers run directly without requiring the `sudo` executable.
- For non-root unattended jobs, configure non-interactive privileges for managers that require escalation.  MPM supports `sudo`, `doas`, `run0`, and `pkexec` on Unix, and `gsudo` or Microsoft's `sudo.exe` on Windows.  MPM's escalation checks fail promptly when a password would be needed without a terminal.  Managers that handle their own privileges, such as `fwupd`, still require a suitable policy or an already privileged job runner.
- The plugin only works with package managers that are both supported by `meta-package-manager` and actually detected on the current server.

## Overview

The plugin exposes a toolset with nine tools:

- [Outdated Packages](#outdated-packages)
- [List All Packages](#list-all-packages)
- [Software Bill of Materials](#software-bill-of-materials)
- [Install Packages](#install-packages)
- [Upgrade Packages](#upgrade-packages)
- [Remove Packages](#remove-packages)
- [Backup Packages](#backup-packages)
- [Restore Packages](#restore-packages)
- [Combined Report](#combined-report)

For most users, the main setup is simple:

1. Install or import the Plugin into xyOps.
2. Create an Event that uses **Package Manager**.
3. Choose the **Outdated Packages** tool.
4. Decide whether you want report-only, e-mail notifications, and/or automatic upgrades.
5. Schedule the Event to run nightly or weekly.

Nightly is a good fit for fast-moving systems. Weekly is a good fit for lower-change environments.

## Common Parameters

These parameters are available at the plugin level:

| Parameter | Description |
|-----------|-------------|
| `MPM Launcher` | Selects how to run `meta-package-manager`: precompiled binary or `uvx`. |
| `Tool Select` | Selects which package-management operation to run. |
| `Package Managers` | JSON object that enables or disables individual package managers. |

### MPM Launcher

Available options:

- `Binary`: Download and cache the precompiled standalone `meta-package-manager` executable, then run it directly.
- `UVX`: Execute `meta-package-manager` via `uvx`, pinned to the plugin's bundled version, assuming `uvx` is already installed on the target server.  The plugin includes the SBOM extras needed for the selected SBOM options.

Why this exists:

- On some Linux systems, the upstream precompiled binaries may require a newer `glibc` than the server provides.
- A common failure looks like: `/lib/x86_64-linux-gnu/libm.so.6: version GLIBC_2.38 not found`.
- The `uvx` option gives users a compatibility fallback when the standalone binary does not run cleanly on their fleet.

Recommended use:

- Use `Binary` if you want the simplest setup and it works on your servers.
- Use `UVX` if you have already standardized on Astral `uv`, or if the standalone binary fails due to `glibc` compatibility issues.
- If you choose `UVX`, make sure it is present on every server that may run the Event.

### Package Managers JSON

By default, the plugin enables all detected package managers except for a select few:

```json
{
  "*": true,
  "cpan": false,
  "uv": false,
  "vscode": false,
  "vscodium": false
}
```

Please adjust to taste.

Behavior notes:

- `*` means "enable all detected managers by default."
- Upgrading the plugin may add newly supported managers to this selection.  Please review the list before enabling automatic upgrades, or set `*` to `false` and explicitly enable the managers you want.
- Any manager explicitly set to `false` is excluded.
- Any manager explicitly set to `true` is included, as long as it is detected on the current server.
- `meta-package-manager` applies its own safe default selection before the plugin applies this configuration.  Managers that MPM classifies as unmaintained are not returned by discovery and cannot be enabled here.
- If no supported managers are detected after filtering, the job fails.

## Supported Package Managers

The bundled `meta-package-manager` supports the following maintained package managers:

- [`am`](https://mpm.run/managers/am/)
- [`antidote`](https://mpm.run/managers/antidote/)
- [`antigen`](https://mpm.run/managers/antigen/)
- [`antigravity-cli-plugins`](https://mpm.run/managers/antigravity-cli-plugins/)
- [`apk`](https://gitlab.alpinelinux.org/alpine/apk-tools)
- [`app-manager`](https://mpm.run/managers/app-manager/)
- [`apt`](https://wiki.debian.org/AptCLI)
- [`apt-mint`](https://github.com/kdeldycke/meta-package-manager/issues/52)
- [`aptitude`](https://mpm.run/managers/aptitude/)
- [`asdf`](https://asdf-vm.com)
- [`aura`](https://mpm.run/managers/aura/)
- [`basalt`](https://mpm.run/managers/basalt/)
- [`bin`](https://mpm.run/managers/bin/)
- [`bob`](https://mpm.run/managers/bob/)
- [`bpkg`](https://mpm.run/managers/bpkg/)
- [`brew`](https://brew.sh)
- [`bun`](https://mpm.run/managers/bun/)
- [`cargo`](https://doc.rust-lang.org/cargo/)
- [`cask`](https://github.com/Homebrew/homebrew-cask)
- [`cave`](https://exherbo.org)
- [`choco`](https://chocolatey.org)
- [`choosenim`](https://mpm.run/managers/choosenim/)
- [`chromebrew`](https://chromebrew.github.io)
- [`claude-code-plugins`](https://mpm.run/managers/claude-code-plugins/)
- [`clib`](https://mpm.run/managers/clib/)
- [`composer`](https://getcomposer.org)
- [`conda`](https://conda.org)
- [`cpan`](https://www.cpan.org)
- [`cran`](https://mpm.run/managers/cran/)
- [`deb-get`](https://github.com/wimpysworld/deb-get)
- [`dkp-pacman`](https://mpm.run/managers/dkp-pacman/)
- [`dnf`](https://github.com/rpm-software-management/dnf)
- [`dnf5`](https://github.com/rpm-software-management/dnf5)
- [`dotnet`](https://mpm.run/managers/dotnet/)
- [`elan`](https://mpm.run/managers/elan/)
- [`emacs`](https://mpm.run/managers/emacs/)
- [`emerge`](https://wiki.gentoo.org/wiki/Portage#emerge)
- [`eopkg`](https://github.com/getsolus/eopkg/)
- [`fink`](https://www.finkproject.org)
- [`fisher`](https://mpm.run/managers/fisher/)
- [`flatpak`](https://flatpak.org)
- [`fwupd`](https://fwupd.org)
- [`gcloud`](https://mpm.run/managers/gcloud/)
- [`gem`](https://rubygems.org)
- [`getnf`](https://mpm.run/managers/getnf/)
- [`gext`](https://mpm.run/managers/gext/)
- [`gh-ext`](https://cli.github.com)
- [`ghcup`](https://mpm.run/managers/ghcup/)
- [`go`](https://mpm.run/managers/go/)
- [`guix`](https://guix.gnu.org)
- [`gup`](https://mpm.run/managers/gup/)
- [`haxelib`](https://mpm.run/managers/haxelib/)
- [`hyprpm`](https://mpm.run/managers/hyprpm/)
- [`ips`](https://mpm.run/managers/ips/)
- [`jpm`](https://mpm.run/managers/jpm/)
- [`julia`](https://mpm.run/managers/julia/)
- [`juliaup`](https://mpm.run/managers/juliaup/)
- [`krew`](https://mpm.run/managers/krew/)
- [`lazy`](https://mpm.run/managers/lazy/)
- [`luarocks`](https://mpm.run/managers/luarocks/)
- [`lure`](https://mpm.run/managers/lure/)
- [`macports`](https://www.macports.org)
- [`mamba`](https://mpm.run/managers/mamba/)
- [`mas`](https://github.com/mas-cli/mas)
- [`mason`](https://mpm.run/managers/mason/)
- [`micro`](https://mpm.run/managers/micro/)
- [`microdnf`](https://mpm.run/managers/microdnf/)
- [`micromamba`](https://mpm.run/managers/micromamba/)
- [`miktex`](https://mpm.run/managers/miktex/)
- [`mise`](https://mise.jdx.dev)
- [`nala`](https://mpm.run/managers/nala/)
- [`nimble`](https://mpm.run/managers/nimble/)
- [`nix`](https://nixos.org)
- [`npm`](https://www.npmjs.com)
- [`octave`](https://mpm.run/managers/octave/)
- [`oh-my-fish`](https://mpm.run/managers/oh-my-fish/)
- [`ollama`](https://mpm.run/managers/ollama/)
- [`opam`](https://mpm.run/managers/opam/)
- [`opkg`](https://git.yoctoproject.org/cgit/cgit.cgi/opkg/)
- [`pacman`](https://wiki.archlinux.org/title/pacman)
- [`pacstall`](https://pacstall.dev)
- [`pamac`](https://mpm.run/managers/pamac/)
- [`paru`](https://github.com/Morganamilo/paru)
- [`pear`](https://mpm.run/managers/pear/)
- [`pearl`](https://mpm.run/managers/pearl/)
- [`pi`](https://mpm.run/managers/pi/)
- [`pikaur`](https://mpm.run/managers/pikaur/)
- [`pip`](https://pip.pypa.io)
- [`pipx`](https://pipx.pypa.io)
- [`pipxu`](https://mpm.run/managers/pipxu/)
- [`pixi`](https://mpm.run/managers/pixi/)
- [`pkcon`](https://www.freedesktop.org/software/PackageKit/)
- [`pkg`](https://github.com/freebsd/pkg)
- [`pkg-tools`](https://man.openbsd.org/pkg_add)
- [`pkgin`](https://pkgin.net)
- [`pkgit`](https://mpm.run/managers/pkgit/)
- [`pkgm`](https://mpm.run/managers/pkgm/)
- [`platformio-core`](https://mpm.run/managers/platformio-core/)
- [`pmerge`](https://mpm.run/managers/pmerge/)
- [`pnpm`](https://pnpm.io)
- [`ports`](https://www.freebsd.org/ports/)
- [`protonplus`](https://mpm.run/managers/protonplus/)
- [`prt-get`](https://mpm.run/managers/prt-get/)
- [`pwsh-gallery`](https://www.powershellgallery.com)
- [`pyenv`](https://mpm.run/managers/pyenv/)
- [`raco`](https://mpm.run/managers/raco/)
- [`roswell`](https://mpm.run/managers/roswell/)
- [`rustup`](https://mpm.run/managers/rustup/)
- [`scoop`](https://scoop.sh)
- [`sdkman`](https://sdkman.io)
- [`sfsu`](https://github.com/winpax/sfsu)
- [`sheldon`](https://mpm.run/managers/sheldon/)
- [`shelly`](https://mpm.run/managers/shelly/)
- [`skills`](https://mpm.run/managers/skills/)
- [`slapt-get`](https://software.jaos.org/)
- [`snap`](https://snapcraft.io)
- [`soar`](https://github.com/pkgforge/soar)
- [`sorcery`](https://sourcemage.org)
- [`spack`](https://mpm.run/managers/spack/)
- [`steamcmd`](https://developer.valvesoftware.com/wiki/SteamCMD)
- [`stew`](https://github.com/marwanhawari/stew)
- [`sun-tools`](https://docs.oracle.com/cd/E86824_01/html/E54763/pkginfo-1.html)
- [`tazpkg`](https://slitaz.org)
- [`tlmgr`](https://www.tug.org/texlive/)
- [`topgrade`](https://github.com/topgrade-rs/topgrade)
- [`trizen`](https://mpm.run/managers/trizen/)
- [`urpmi`](https://wiki.mageia.org/en/URPMI)
- [`uv`](https://docs.astral.sh/uv)
- [`uvx`](https://docs.astral.sh/uv/guides/tools/)
- [`vagrant`](https://mpm.run/managers/vagrant/)
- [`vcpkg`](https://mpm.run/managers/vcpkg/)
- [`vim-pack`](https://neovim.io/doc/user/pack.html)
- [`vscode`](https://code.visualstudio.com)
- [`vscodium`](https://vscodium.com)
- [`whalebrew`](https://mpm.run/managers/whalebrew/)
- [`winget`](https://github.com/microsoft/winget-cli)
- [`xbps`](https://github.com/void-linux/xbps)
- [`xcodes`](https://mpm.run/managers/xcodes/)
- [`yarn`](https://yarnpkg.com)
- [`yarn-berry`](https://yarnpkg.com)
- [`yay`](https://github.com/Jguer/yay)
- [`yazi`](https://mpm.run/managers/yazi/)
- [`yum`](http://yum.baseurl.org)
- [`zef`](https://mpm.run/managers/zef/)
- [`zerobrew`](https://github.com/lucasgelfond/zerobrew)
- [`zeroinstall`](https://mpm.run/managers/zeroinstall/)
- [`zim`](https://mpm.run/managers/zim/)
- [`zinit`](https://github.com/zdharma-continuum/zinit)
- [`zplug`](https://mpm.run/managers/zplug/)
- [`zvm`](https://mpm.run/managers/zvm/)
- [`zypper`](https://en.opensuse.org/Portal:Zypper)

Important notes:

- Support here means `meta-package-manager` knows how to work with the manager.
- Actual availability still depends on your operating system and what is installed on the target server.
- Each manager supports its own set of operations.  A manager may support inventory or upgrades without supporting an outdated-package query.
- The plugin automatically queries the current server and only operates on managers that are detected locally.

MPM still contains integrations for the following unmaintained package managers, but excludes them from default discovery.  This plugin follows that safer upstream default and does not operate on them:

- [`apm`](https://atom.io/packages)
- [`apt-cyg`](https://github.com/transcode-open/apt-cyg)
- [`pacaur`](https://github.com/E5ten/pacaur)
- [`swupd`](https://github.com/clearlinux/swupd-client)
- [`volta`](https://volta.sh)

### Existing MPM Configuration

If your servers use their own MPM configuration, please check these settings:

- The `--ignore-auto-updates` / `--include-auto-updates` options and the global and per-manager `ignore_auto_updates` settings have been removed.  The plugin does not use these settings, so its default behavior is unchanged: auto-updating Homebrew casks remain excluded from outdated reports and full upgrades.
- Custom manager definitions are now refused when loaded from remote or unsafe configuration files.  If you use custom definitions, make sure the local configuration file and its containing directory are writable only by the account running MPM.

To include auto-updating casks, replace the old setting with the following configuration:

```toml
[mpm.overrides.cask]
operations.outdated.extra_args = ["--greedy"]
operations.upgrade_all.extra_args = ["--greedy"]
```

For older MPM configuration files or environment variables, please also check these migration notes:

- Per-manager overrides now belong in `[mpm.overrides.<id>]`, replacing `[mpm.managers.<id>]`.  The old sections are ignored with a warning.
- Negative manager settings such as `no_brew = true` and `MPM_NO_BREW=true` become `brew = false` and `MPM_BREW=false`.
- Cooldown configuration now uses `[mpm.cooldown]` with `period` and `policy` keys.  The old `[mpm] cooldown` string still sets the period with a deprecation warning.
- Automatically discovered configuration files now layer together, with project settings taking precedence over machine-wide settings.  MPM reads these files in addition to the plugin's parameters.
- Starting in MPM 8.3.0, a list set in both project and machine-wide configuration files is taken from the project file alone, rather than combining the two lists.

The plugin's `Package Managers` JSON format is unchanged.  Please see the upstream [MPM release notes](https://github.com/kdeldycke/meta-package-manager/releases) for the configuration migration details.

## Tool Reference

### Outdated Packages

Checks all selected package managers for available upgrades, generates a Markdown report in the job output, optionally sends an e-mail, and can optionally perform the upgrades.

This is the best tool to use for a scheduled nightly or weekly maintenance event.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Send Email` | No | Send an e-mail containing the outdated package report. |
| `Perform Upgrades` | No | Actually perform all available upgrades across the selected package managers. |
| `Email Addresses` | No | Comma-separated destination list for notification e-mails. |

Behavior notes:

- If no outdated packages are found, the job succeeds and exits quietly.
- If `Send Email` is enabled, e-mail is only sent when outdated packages are found, and `Email Addresses` is populated.
- To reduce duplicate notifications, the plugin remembers the last exact outdated report it e-mailed and skips re-sending the same report again.
- If `Perform Upgrades` is enabled, upgrades are executed after the report is generated.

Recommended use:

- Schedule this tool nightly or weekly.
- Start with `Perform Upgrades` disabled until you are comfortable with the reporting.
- Once validated, you can enable automatic upgrades if that matches your maintenance policy.

### List All Packages

Generates a Markdown report listing **all** installed packages across the selected package managers, and can optionally send the report by e-mail.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Send Email` | No | Send an e-mail containing the installed package report. |
| `Email Addresses` | No | Comma-separated destination list for notification e-mails. |

Behavior notes:

- The report is attached to the job output as Markdown.
- Unlike the outdated report, this is a full inventory of all installed packages.
- On FreeBSD, `pkg` reports every package registered in its database, including automatically installed dependencies.
- If `Send Email` is enabled, the plugin sends the report after the job succeeds.

This tool is useful for audits, baseline inventory snapshots, and software review workflows.

### Software Bill of Materials

Generates a SBOM file for the selected package managers and attaches it to the xyOps job output.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `SBOM Format` | Yes | SBOM standard to use: `SPDX` or `CycloneDX`. |
| `File Format` | Yes | Output file format.  See below. |
| `Vulnerability Lookup` | No | Query OSV.dev for known vulnerabilities and include the results in the SBOM where supported. |

Supported SBOM combinations:

| Standard | JSON | XML | YAML | TAG | RDF |
|----------|------|-----|------|-----|-----|
| `SPDX` | Yes | Yes | Yes | Yes | Yes |
| `CycloneDX` | Yes | Yes | No | No | No |

Behavior notes:

- The generated filename looks like `sbom-STANDARD-SERVERID.EXT`, for example `sbom-spdx-s12345.json`.
- The file is attached to the job output for download or downstream workflow use.
- `CycloneDX` only supports `JSON` and `XML`.
- MPM 8.3.0 uses registered ecosystem pURLs where available, such as `pkg:pypi/` for pip packages.  CycloneDX retains the manager-based identifier as `bom-ref`; SPDX retains it as an additional external reference.  Please account for this change if downstream tools consume the generated SBOMs.
- By default, SBOM generation is fully offline and only uses local package-manager data.
- If `Vulnerability Lookup` is enabled, the plugin passes `--network` to `meta-package-manager`, which sends package coordinates to [OSV.dev](https://osv.dev) for vulnerability lookup.  Leave this disabled if your environment should not make external SBOM enrichment requests.

This is a good fit for compliance, security, asset inventory, and software supply chain workflows.

### Install Packages

Installs one or more specific packages using the selected package managers.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Package IDs` | Yes | Comma-separated list of package IDs to install. Versions may be included with `@version` when supported by the underlying package manager. |

Behavior notes:

- The plugin passes the package IDs through to `meta-package-manager`.
- Whether version pinning works depends on the underlying package manager.
- You should generally target this at the specific server where you want the installation to occur.

Example:

```text
git,curl,jq
```

Example with versions where supported:

```text
node@22,npm@10
```

### Upgrade Packages

Upgrades one or more specific packages using the selected package managers.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Package IDs` | Yes | Comma-separated list of package IDs to upgrade. Versions may be included with `@version` when supported by the underlying package manager. |

Behavior notes:

- This is for targeted upgrades, not a full "upgrade everything" pass.
- For full automatic maintenance, the **Outdated Packages** tool with `Perform Upgrades` is usually the better choice.

### Remove Packages

Removes one or more specific packages using the selected package managers.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Package IDs` | Yes | Comma-separated list of package IDs to remove. |

Behavior notes:

- This is a destructive operation.
- Removal keeps orphaned dependencies in place.  The plugin does not request MPM's optional orphan cascade.
- Use with care, especially on shared servers or servers managed by configuration tools.

### Backup Packages

Creates a TOML backup of the current installed package state and attaches it to the job output.

This gives you a portable package manifest that can later be fed back into the plugin using the **Restore Packages** tool.

Parameters:

- None

Behavior notes:

- The generated filename looks like `packages-SERVERID.toml`.
- The backup file is attached to the job output.
- This is useful before major upgrades, migrations, or server rebuilds.

### Restore Packages

Restores package state from a TOML backup file that is provided as job input.

Parameters:

- None

Behavior notes:

- The plugin expects an input file attached to the job.
- It uses the first input file as the restore source.
- If no input file is present, the job fails.

Typical usage:

1. Run **Backup Packages** on a source server.
2. Download or pass the generated TOML file into another workflow step.
3. Run **Restore Packages** with that TOML file attached as job input.

### Combined Report

This tool merges multiple outdated-package reports into one combined Markdown report and can optionally send it by e-mail.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `Send Email` | No | Send an e-mail containing the combined report. |
| `Email Addresses` | No | Comma-separated destination list for notification e-mails. |

This tool is designed to receive [Outdated Packages](#outdated-packages) reports from multiple servers as job input data, by way of a [xyOps Workflow](https://docs.xyops.io/workflows), and a [Multiplex](https://docs.xyops.io/workflows/multiplex-controller) / [Join](https://docs.xyops.io/workflows/join-controller) operation.  Example workflow:

<p align="center"><img src="https://raw.githubusercontent.com/pixlcore/xyplug-pkg/refs/heads/main/images/workflow.png" alt="Example Workflow"/></p>

The idea here is that you multiplex the "Outdated Packages" jobs across your server fleet (or any target groups you want), and then those reports are piped through a Join controller, so they are all collected and combined before calling the "Combined Report" tool as a final job.

Behavior notes:

- This tool expects multiplexed input data items from upstream jobs.
- It is designed to run after multiple **Outdated Packages** jobs have completed.
- It produces a combined server summary plus a combined package summary.
- Like the single-server outdated report, it de-duplicates identical e-mail reports.

## Scheduling Recommendation

For most installations, the best starting point is to create a scheduled Event that uses **Outdated Packages**:

- Run nightly or weekly
- Send e-mail notifications
- Optionally perform upgrades
- Target the server or group of servers whose packages you want to manage

Suggested rollout:

1. Start with report-only mode.
2. Add e-mail notifications so the report reaches the right people.
3. After you trust the results, enable automatic upgrades if desired.

If you want a cluster-wide summary, build a workflow that runs **Outdated Packages** across multiple servers, then joins the outputs into **Combined Report**.

## Runtime Behavior

A few details about how the plugin works at runtime:

- The plugin can launch `meta-package-manager` in one of two ways, depending on your `MPM Launcher` selection.
- In `Binary` mode, the plugin downloads the standalone `meta-package-manager` binary from GitHub Releases the first time it runs on a server and caches it locally for reuse.
- In `UVX` mode, the plugin invokes `uvx meta-package-manager[sbom-offline]==VERSION` instead of downloading a standalone binary.  If `Vulnerability Lookup` is enabled for the SBOM tool, it uses `meta-package-manager[sbom-offline,sbom-online]==VERSION` instead.
- When running with an effective user ID of `0`, the plugin passes MPM's global `--no-sudo` option because the job is already privileged.
- Each non-combo run first asks `meta-package-manager` which maintained package managers are available on the current server.
- The plugin filters that list using your `Package Managers` JSON configuration.
- Reports are emitted back to xyOps as Markdown job output.
- MPM also prints a package-change report in the job log after install, upgrade, remove, and restore operations.  These operations take additional inventory readings to report what changed.  Packages held back by a cooldown use the status `cooldown`, with release and eligibility dates when available.
- Generated files such as SBOM and package backup files are attached to the job output.

## Local Testing

The plugin expects a xyOps job payload on STDIN and emits [XYWP](https://docs.xyops.io/xywp) / report output on STDOUT.

If you select the `Binary` launcher, the plugin will attempt to download the standalone `meta-package-manager` binary from GitHub Releases on first run.

If you select the `UVX` launcher, make sure `uvx` is installed and available in the server's `PATH`.

### Report Only Example

```sh
cat <<'JSON' | node index.js
{
  "xy": 1,
  "type": "job",
  "id": "jtestpkg001",
  "event": "etestpkg001",
  "plugin": "ptestpkg001",
  "server": "local",
  "temp_dir": "/tmp",
  "params": {
    "tool": "outdated",
    "send_email": false,
    "do_upgrade": false,
    "email_addrs": "",
    "managers": {
      "*": true
    }
  },
  "input": {
    "data": {},
    "files": []
  }
}
JSON
```

## Data Collection

This plugin does not collect telemetry, analytics, or usage metrics.

Requests made by the underlying package managers, and by GitHub Releases when downloading the standalone `meta-package-manager` binary, may be logged by those services according to their own policies.

## Credits

This plugin is powered by [meta-package-manager](https://github.com/kdeldycke/meta-package-manager), by Kevin Deldycke, licensed under GPL-2.0.

## License

MIT.
