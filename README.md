
# 🌙 Project Moonlight

### Bringing Persona 3 Reload's Xbox Series Version to Dev Mode

Project Moonlight is an experimental research and development project investigating the feasibility of running the original **Xbox Series X|S retail version of Persona 3 Reload** within an Xbox Dev Mode environment.

The ultimate objective is to explore whether the original game's compiled code and functionality can be made operational in Dev Mode, potentially through recompilation and other documented, technically viable approaches.

This is not a recreation of Persona 3 Reload, nor is the goal to develop a conventional game compatibility layer.

The focus is the original Xbox Series version.

---

## 🎯 Project Objectives

Project Moonlight aims to investigate:

- The architecture of the original Xbox Series X|S release.
- The game's executable format and compiled-code structure.
- The differences between Xbox Retail Mode and Dev Mode.
- Runtime dependencies and platform-specific APIs.
- The feasibility of recompilation.
- Graphics, audio, input, and filesystem requirements.
- Application packaging and integration possibilities.
- Whether the original game's functionality can operate within Dev Mode.

## 🔬 Research Areas

### 1. Retail Game Architecture

Investigate the original Xbox Series version's documented architecture and technical requirements.

Areas of interest:
- Executable structure.
- CPU architecture and instruction sets.
- Runtime dependencies.
- System API requirements.
- Application lifecycle.
- Graphics and audio subsystems.

### 2. Recompilation Research

Investigate whether recompilation could provide a viable route toward executing the original game's compiled functionality in a Dev Mode-compatible environment.

Potential areas:
- Binary analysis.
- Instruction translation.
- ABI compatibility.
- Runtime reconstruction.
- Platform-specific functionality.

Recompilation is a research direction, not an assumed solution.

### 3. Xbox Dev Mode Integration

Investigate the capabilities and restrictions of the Xbox Dev Mode environment.

Areas of interest:
- UWP application architecture.
- Available system APIs.
- Graphics capabilities.
- Input handling.
- Audio output.
- Filesystem access.
- Application isolation.
- Supported deployment mechanisms.

### 4. Runtime and Package Feasibility

Determine which aspects of the original retail game's execution environment can be supported through documented development mechanisms.

This includes investigating package requirements, application identity, licensing, runtime dependencies, and platform security restrictions.

---

## 🛠️ Development Environment

| Technology | Intended Use |
|---|---|
| C++ | Native development and low-level research |
| C# | UWP application development |
| UWP | Xbox Dev Mode environment |
| Direct3D | Graphics research |
| Visual Studio | Compilation and debugging |
| Git | Version control |
| Codex | AI-assisted research and development |

Technology choices are provisional and will depend on research findings.

## 📁 Repository Structure

```text
Project-Moonlight/
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── PROJECT_SCOPE.md
│   ├── FEASIBILITY.md
│   ├── RETAIL_ARCHITECTURE.md
│   ├── DEV_MODE_ARCHITECTURE.md
│   └── RESEARCH_LOG.md
│
├── research/
│   ├── executable-analysis/
│   ├── runtime-dependencies/
│   ├── recompilation/
│   └── platform-limitations/
│
├── experiments/
│   └── README.md
│
├── source/
│   └── README.md
│
└── tests/
    └── README.md
```

## 🗺️ Roadmap

### Phase 0 — Project Foundation
- [x] Establish project identity.
- [x] Define the primary objective.
- [ ] Create GitHub repository.
- [ ] Establish research documentation.
- [ ] Configure development environment.

### Phase 1 — Technical Investigation
- [ ] Investigate the original retail game's architecture.
- [ ] Document Xbox Retail Mode and Dev Mode differences.
- [ ] Identify documented runtime dependencies.
- [ ] Investigate executable architecture.
- [ ] Evaluate recompilation approaches.
- [ ] Identify platform restrictions.

### Phase 2 — Feasibility Assessment
- [ ] Evaluate executable compatibility.
- [ ] Evaluate runtime compatibility.
- [ ] Investigate graphics and audio requirements.
- [ ] Investigate input and filesystem requirements.
- [ ] Determine whether a legitimate integration path exists.
- [ ] Publish initial feasibility report.

### Phase 3 — Experimental Development
- [ ] Establish a minimal Dev Mode research application.
- [ ] Develop isolated technical prototypes.
- [ ] Evaluate supported runtime integration.
- [ ] Validate individual subsystems.

### Phase 4 — Long-Term Objective
- [ ] Determine whether the original game can operate in Dev Mode.
- [ ] Address remaining technical limitations.
- [ ] Evaluate performance and stability.
- [ ] Document the final results.

All later phases are conditional on the feasibility findings.

---

## 🔐 Research Principles

Project Moonlight follows responsible research practices:

- No DRM circumvention.
- No package-signature or platform-security bypasses.
- No unauthorized access to protected game content.
- No redistribution of proprietary executables or assets.
- Prefer documented APIs and legitimate development mechanisms.
- Keep experimental findings reproducible.
- Clearly distinguish verified facts from hypotheses.

Owning a digital retail copy does not automatically grant access to protected executable contents or permission to bypass platform restrictions.

## 📚 References

- [Microsoft Xbox Developer Documentation](https://learn.microsoft.com/en-us/gaming/)
- [Microsoft UWP Documentation](https://learn.microsoft.com/en-us/windows/uwp/)
- [Microsoft Direct3D Documentation](https://learn.microsoft.com/en-us/windows/win32/direct3d)
- [Persona 3 Reload Official Website](https://p3re.jp/)

## ⚠️ Disclaimer

Project Moonlight is an independent experimental research project.

It is not affiliated with, endorsed by, or associated with ATLUS, SEGA, or Microsoft.

Persona 3 Reload and all associated intellectual property belong to their respective owners.

This repository does not distribute the game or its proprietary assets.

---

<p align="center">
  <b>PROJECT MOONLIGHT</b>
  <br>
  <i>One game. One console. A different environment.</i>
  <br>
  🌙
</p>
