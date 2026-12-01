# Adversary Emulation & Detection Engineering Repository

Welcome to my public adversary emulation repository. This project contains safe, repeatable attack simulations and multi-stage threat scenarios mapped to the **MITRE ATT&CK®** framework. Each playbook demonstrates how real-world adversary techniques behave in an environment and documents the exact log sources, event IDs, and behavioral artifacts defenders need to build reliable detections.

---

## What's Inside

* **`/simulations`** — Controlled, benign atomic tests (Atomic Red Team & custom PowerShell/Python/Bash scripts) organized by MITRE ATT&CK tactic.
* **`/scenarios`** — End-to-end adversary emulation chains (e.g., Ransomware Pre-Impact, Credential Harvesting, Lateral Movement).

---

## Emulation & Validation Methodology

Every simulation in this repository follows a structured, safety-first process:

1. **Threat Mapping:** Select high-priority techniques observed in active threat campaigns and map them to MITRE ATT&CK.
2. **Safe Execution:** Run non-destructive emulation commands in an isolated lab environment, including clean-up steps to revert system changes.
3. **Telemetry Capture:** Collect and inspect raw endpoint and network logs generated during execution.
4. **Detection Blueprinting:** Document the exact parent-child process trees, command-line arguments, file modifications, and event IDs required for SOC teams to write vendor-agnostic detections.

---

## Tech Stack & Tooling

* **Emulation Frameworks:** Atomic Red Team (`Invoke-AtomicRedTeam`), MITRE Caldera, Custom Python & PowerShell Scripts
* **Telemetry Collection:** Microsoft Sysmon (SwiftOnSecurity / Olaf Hartong configs), Windows Event Viewer, Wireshark / Zeek
* **Mapping & Reporting:** MITRE ATT&CK Navigator

---

## Repository Structure

```text
├── simulations/
│   ├── execution/
│   ├── persistence/
│   ├── credential-access/
│   └── lateral-movement/
├── scenarios/
│   └── ransomware-emulation-chain/
├── navigator-layers/
│   └── simulated-techniques.json
└── README.md
```
## Freelance Adversary Emulation & Purple Team Services

I help SOC teams, startups, and MSSPs test their visibility against real-world MITRE ATT&CK techniques and identify logging or detection gaps before attackers do.

* **Services:** Threat-Focused Simulation Sprints, Purple Team Exercises, Telemetry Gap Assessments
* **Service Menu & Pricing:** [Link to your 1-page service menu]
* **Connect on LinkedIn:** [Your LinkedIn URL]
* **Contact:** [Your Email Address]
