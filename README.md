# Dev Setup (Windows 11 + WSL2 Ubuntu + VS Code Remote)

This repo documents my reproducible dev environment for AI/LLM engineering using:
- Windows 11 (host)
- WSL2 Ubuntu 22.04+ (Linux dev runtime)
- VS Code Remote - WSL
- Git + SSH (GitHub)
- Ubuntu build tools for Python/ML packages

## Why this exists
- Portfolio proof that I can set up a clean, reproducible dev workflow.
- Eliminates “works on my machine” issues by documenting exact steps and verification commands.

---

## 0) Baseline Requirements
- Windows 11
- BIOS Virtualization enabled (VT-x / AMD-V)
- WSL2 enabled
- Ubuntu 22.04+ installed

Verify (PowerShell):
```powershell
wsl --status
wsl -l -v
