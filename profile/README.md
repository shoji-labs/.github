<div align="center">

# Shoji Labs

### A terminal workbench for any OS.

**Sessions that survive** · **A prompt that's a file manager** · **Agents that share your shell**

`Windows` · `macOS` · `Linux`

**[Get started at shoji-labs.github.io →](https://shoji-labs.github.io)**

[![VTree](https://img.shields.io/powershellgallery/v/PwrVTree?label=VTree&color=2b6cb0)](https://www.powershellgallery.com/packages/PwrVTree)
[![PwrAgent](https://img.shields.io/powershellgallery/v/PwrAgent?label=PwrAgent&color=6b46c1)](https://www.powershellgallery.com/packages/PwrAgent)
[![wmux](https://img.shields.io/github/v/release/shoji-labs/wmux?label=wmux&color=2f855a)](https://github.com/shoji-labs/wmux/releases)
[![PwrSvg](https://img.shields.io/powershellgallery/v/PwrSvg?label=PwrSvg&color=c05621)](https://www.powershellgallery.com/packages/PwrSvg)
[![ShojiTty](https://img.shields.io/nuget/v/ShojiTty?label=ShojiTty&color=4a5568)](https://www.nuget.org/packages?q=ShojiTty)

<img src="https://raw.githubusercontent.com/shoji-labs/.github/main/profile/assets/demo.gif" alt="Inside an SSH session: wmux new, VTree browsing pictures as thumbnails and tagging five, dir $Tagged at the eXecute prompt, claude -AttachTerminal splitting the window, a hey message and ics { $myParameters } in the attached pane, then Ctrl-B d and wmux attach showing everything still running" width="960">

</div>

---

## One window, the whole workflow

The film above, step by step, on a Windows machine reached over SSH. The same commands run on a
Mac or a Linux box: a file manager, a live prompt and a coding agent that works in the same
PowerShell session you do.

```powershell
wmux new -s demo           # 1. a session that outlives the SSH connection
vtree                      # 2. the prompt becomes an XTreeGold-style file manager
                           #    Alt+F: thumbnails; t: tag; x: eXecute opens a real prompt
dir $Tagged                # 3. the tagged pictures, as paths
claude -AttachTerminal     # 4. Claude Code starts, and the window splits
hey -Wait 'Please give me the parameters for Get-Forecast from this repo and place them in $myParameters'
ics { $myParameters }      # 5. the agent's variable, read in your pane
                           # 6. Ctrl-B d detaches...
wmux attach -t demo        #    ...and everything is still running
```

1. **[wmux](https://github.com/shoji-labs/wmux)** holds the session. Detach, drop the SSH
   connection, close the laptop; `wmux attach` brings back VTree and the agent mid-task.
2. **[VTree](https://github.com/shoji-labs/VTree)** is the PowerShell prompt in file-manager
   form. `$PWD` follows the cursor, and `$Tagged` is whatever you tagged, ready for any
   command.
3. **eXecute** (`x`) is not a fake shell: it is pwsh with PSReadLine, your history and your
   profile, running in a pane beside the tree.
4. **[PwrAgent](https://github.com/shoji-labs/PwrAgent)** starts Claude Code with a persistent
   pwsh session as its only shell, and `-AttachTerminal` splits the window (wmux, Windows
   Terminal or iTerm) into a second pane that **enters that same session**. You type
   `hey <message>` and it answers there; `ics { }` runs in the agent's session, so the
   objects it parks are yours to use.
5. The pictures in the film were drawn as SVG and rendered to PNG by
   **[PwrSvg](https://github.com/shoji-labs/PwrSvg)**.

---

## The showcase

<table>
<tr>
<td width="50%" valign="top">

### [VTree](https://github.com/shoji-labs/VTree)

An XTreeGold / ZTreeWin-style file manager **for every PowerShell drive**, as a mode of
the pwsh console.

- The file system, the registry, `Env:`, certificates, a SQLite database, a zip: one tree.
- `$Tagged` *is* the tagged files. Tag in the UI, `$Tagged | Remove-Item` at the prompt.
- Command letters run the real cmdlets, with `-WhatIf` and real errors.
- Copies and moves are `Get-Job` jobs; the tree updates while they run.
- A viewer for files of any size: text, hex, JSON/XML/CSV as records, Markdown, syntax colours.
- Windows, Linux, macOS, and over SSH.

```powershell
Install-PSResource PwrVTree
vtree
```

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/shoji-labs/VTree/main/docs/design/drive-consoles.png" alt="VTree with two eXecute consoles on the C: drive" width="100%">

<img src="https://raw.githubusercontent.com/shoji-labs/VTree/main/docs/design/own-console-tui.png" alt="vim running inside a VTree pane under the tree" width="100%">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [wmux](https://github.com/shoji-labs/wmux)

**Detachable sessions on Windows, macOS and Linux.** Written in Rust, on ConPTY or a Unix PTY.

- Detach, close the window, reattach later: the shell keeps running.
- Survives a dropped SSH connection.
- Windows and panes with tmux's keys, targets and formats. On Windows it also ships as
  `tmux.exe`, so tools written for tmux just work there.
- `wmux run` executes PowerShell in a session and returns **objects**, not screen-scraped
  text. A script, or an agent, gets a shell that remembers.
- On Windows, `--legacy` hosts classic console programs, and `default-host` makes wmux the
  default terminal.

```powershell
irm https://shoji-labs.github.io/install.ps1 | iex   # wmux, pwsh and the modules, any OS
Install-PSResource PwrTmux                           # wmux run → real objects
```

</td>
<td width="50%" valign="top">

### [PwrAgent](https://github.com/shoji-labs/PwrAgent)

**Every console coding agent, native to PowerShell.**

| Alias | Agent |
|---|---|
| `claude` | Claude Code |
| `codex` | Codex CLI |
| `copilot` | GitHub Copilot CLI |
| `agy` | Antigravity CLI |
| `grok` | Grok Build |
| `qwen` | Qwen Code |
| `opencode` | opencode |

- One persistent pwsh session as an MCP server replaces each agent's throwaway shell.
- Skills shipped by your modules are linked in and loaded on demand, not pasted into every
  request.
- `-AttachTerminal` shares the session with you; `-Happier` drives it from a phone;
  `-Local` runs it on your own GPU through ollama.

```powershell
Install-Module PwrAgent
claude -AttachTerminal
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PwrSvg](https://github.com/shoji-labs/PwrSvg)

**SVG straight to the terminal.** SkiaSharp rendering, Sixel output, no files in between.

```powershell
Install-Module PwrSvg
"<svg width='100' height='100'>
   <circle cx='50' cy='50' r='40' fill='#ff6b6b'/>
 </svg>" | Out-ConsoleSvg

ConvertTo-Png -Path logo.svg -OutFile logo.png -Width 512
```

Charts, diagrams and badges an agent writes as SVG become pictures in the same pane.

</td>
<td width="50%" valign="top">

### [ShojiTty](https://github.com/shoji-labs/ShojiTty)

**The console UI framework under VTree**, for any .NET 8+ app. No PowerShell dependency,
NativeAOT clean.

<img src="https://raw.githubusercontent.com/shoji-labs/infrastructure/main/assets/shojitty/windows-and-console.png" alt="A data viewer beside a live PowerShell console, each in its own window" width="100%">

Transactional VT output, a portable pseudo console (ConPTY and Unix PTY), controls, layout,
themes, overlapping windows, Markdown and TextMate syntax colouring.

```powershell
dotnet add package ShojiTty
```

</td>
</tr>
</table>

---

## How it fits together

```mermaid
flowchart LR
    subgraph Session["wmux session (survives close and SSH drops)"]
        VT["VTree<br/>file manager = your prompt"]
        EX["eXecute pane<br/>pwsh + PSReadLine"]
        CL["claude / codex / copilot ...<br/>via PwrAgent"]
        AT["attached terminal<br/>hey, shared variables"]
    end
    MCP[("persistent pwsh session<br/>(Pwsh MCP server)")]
    VT -- x --> EX
    EX -- "claude -AttachTerminal" --> CL
    CL <--> MCP
    AT <--> MCP
    CL -. "split-window" .-> AT
    TTY["ShojiTty<br/>controls, PTY, VT"] --> VT
    SVG["PwrSvg<br/>Out-ConsoleSvg"] --> AT
    PROV["PwrSqlite / PwrArchive<br/>drives"] --> VT
```

## The principles

- **Objects, not text.** `wmux run` deserialises CLIXML; PwrCortex returns a live
  `[Process]`; PwrGit and PwrUnifi return typed rows with lazy detail. Agents read less and
  get more right.
- **Everything is a drive.** A database, an archive, the registry: browsed with
  `Get-ChildItem`, shown by VTree, scripted by the agent with the same cmdlets.
- **The agent shares your session.** No cold shell per command, no copy-paste between
  windows: what it computes is a variable you can pipe.
- **Teach with skills, not prompts.** A module ships `skills/<name>/SKILL.md`; PwrAgent links
  it, and the agent pays for it only when a task needs it.
- **Secrets by reference.** Modules persist an `op://` reference, never the secret.

---

## Everything in the lab

| | Repository | What it does |
|---|---|---|
| **Console UI** | [VTree](https://github.com/shoji-labs/VTree) | XTreeGold-style file manager for every PowerShell drive |
| | [ShojiTty](https://github.com/shoji-labs/ShojiTty) | .NET console UI framework: surfaces, controls, PTY, themes, windows |
| | [wmux](https://github.com/shoji-labs/wmux) | Terminal session persistence and panes for Windows, macOS and Linux |
| | [PwrTmux](https://github.com/shoji-labs/PwrTmux) | PowerShell front end for wmux: `wmux run` returns objects |
| | [PwrSvg](https://github.com/shoji-labs/PwrSvg) | SVG to PNG and to Sixel in the terminal |
| **Agentic** | [PwrAgent](https://github.com/shoji-labs/PwrAgent) | Claude Code, Codex, Copilot and more, with a shared persistent pwsh session |
| | [PwrCortex](https://github.com/shoji-labs/PwrCortex) | LLM agent and swarm engine whose results are real .NET objects |
| | [PwrGit](https://github.com/shoji-labs/PwrGit) | Git queries and PR threads as lean objects, to keep agent context small |
| **Providers** | [PwrSqlite](https://github.com/shoji-labs/PwrSqlite) | A SQLite database as a PowerShell drive |
| | [PwrArchive](https://github.com/shoji-labs/PwrArchive) | zip, tar and gz mounted as read-only drives |
| | [PwrSearch](https://github.com/shoji-labs/PwrSearch) | Fast directory search and `go` navigation for huge trees |
| **Shell** | [PwrOnePass](https://github.com/shoji-labs/PwrOnePass) | 1Password references, one biometric unlock per machine |
| | [PwrSudo](https://github.com/shoji-labs/PwrSudo) | `sudo` for PowerShell: gsudo on Windows, native sudo elsewhere |
| **Home and devices** | [PwrHass](https://github.com/shoji-labs/PwrHass) | Home Assistant states and service calls |
| | [PwrUnifi](https://github.com/shoji-labs/PwrUnifi) | UniFi Network and Protect: sites, users, cameras, clips |
| | [PwrPrusa](https://github.com/shoji-labs/PwrPrusa) | PrusaLink: printer status, jobs and uploads |
| | [PwrImmich](https://github.com/shoji-labs/PwrImmich) | Immich search mapped to the originals on your share |
| **Build** | [infrastructure](https://github.com/shoji-labs/infrastructure) | Shared CI, release-please and NativeAOT workflows |

Every repository runs on Windows, macOS and Linux, except PwrBuild, which drives the Visual
Studio toolchain on Windows and bridges to it from WSL.
[The platform table](https://shoji-labs.github.io/#platforms) has the details.

## Get started

One line installs PowerShell 7.6+, wmux, and the VTree, PwrAgent, PwrTmux and PwrSvg modules,
for the current user. **[shoji-labs.github.io](https://shoji-labs.github.io)** has copy buttons,
step-by-step instructions and a dry run.

| | |
|---|---|
| **Windows** | `irm https://shoji-labs.github.io/install.ps1 \| iex` |
| **macOS** | `curl -fsSL https://shoji-labs.github.io/install.sh \| sh` |
| **Linux** | `curl -fsSL https://shoji-labs.github.io/install.sh \| sh` |

Already have pwsh on macOS or Linux? `irm https://shoji-labs.github.io/install.ps1 | iex` works
there too. Then, on any of them:

```powershell
wmux new -s work
vtree
# x, then:
claude -AttachTerminal
```

<div align="center">

<sub>MIT licensed. Windows, macOS and Linux, PowerShell 7.6+. Made with care in the console.</sub>

</div>
