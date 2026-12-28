# Mutina | Agentic Engineering Workflow

**Author:** Yavuz Özmetin — Mutina Medya  
**Focus:** AI-Assisted Software Engineering, Agent Workflows, Software Quality & Independent Validation  
**Last Updated:** December 28, 2026

## 1. Overview

This repository documents my practical approach to AI-assisted software development using structured agent instructions, architectural constraints, automated testing, independent validation, and human-controlled release management.

My approach is based on a simple principle:

> AI-generated code is not accepted simply because it works or passes existing tests. It must satisfy independently defined engineering requirements.

## 2. Engineering Workflow

```mermaid
flowchart TD
    A[Business Requirements] --> B[Architecture and Specifications]
    B --> C[Structured MASTER Task]
    C --> D[AI-Assisted Implementation]
    D --> E[Automated Regression Testing]
    E --> F[Independent Validation]
    F --> G{Acceptance Criteria Met?}
    G -->|No| H[Root Cause Analysis]
    H --> C
    G -->|Yes| I[Human Approval]
    I --> J[SHA-256 Checkpoint]
    J --> K[Controlled Release]
```

## 3. Agent Task Protocol

I organize development into structured engineering stages called MASTER tasks.

Each task defines:

- Business and technical objectives
- Explicit implementation scope
- Architectural constraints
- Protected files and components
- Acceptance criteria
- Required regression tests
- Security and integrity requirements
- Reporting requirements
- Stop conditions
- Human approval requirements

Agents are not authorized to expand the project scope or release new versions without approval.

### Representative Task Specification

The following is a simplified example of my task format.

```yaml
task: MASTER19
objective: Correct dependency resolution semantics

constraints:
  - Preserve existing application behavior
  - Do not execute analyzed project source code
  - Preserve previous release artifacts
  - Do not initiate a new release

validation:
  - Existing regression suite
  - Independent CPython reference scenarios
  - Real project reacceptance
  - TypeScript type checking
  - Windows application acceptance
  - SHA-256 integrity verification

acceptance:
  - All required checks must pass
  - Findings must be documented
  - Human approval is required
```

## 4. Case Study: Mutina Intelligence Platform

Mutina Intelligence Platform (MIP) is an independent desktop software project focused on local project analysis, software security assessment, dependency analysis, and optimization-based decision support.

### MASTER18 — Acceptance Failure

Although the existing regression suite passed, additional acceptance testing identified four incorrect dependency-resolution behaviors:

1. Missing package members were not correctly classified as unresolved.
2. Analysis coverage could incorrectly be reported as complete.
3. Package attributes could incorrectly produce submodule dependency edges.
4. Implicit parent-package loading was not fully represented.

The acceptance result was marked as FAIL.

A passing regression suite was not considered sufficient evidence of correctness.

### MASTER19 — Root Cause Correction

A targeted correction cycle was initiated with independent CPython reference scenarios and real-project reacceptance.

| Verification Category | Reported Result |
|---|---:|
| Existing regression suite | 1691/1691 PASS |
| Additional automated checks | 20/20 PASS |
| Independent CPython scenarios | 26/26 PASS |
| Newly identified dependency edges verified | 842 |
| Checkpoint file integrity | 537/537 PASS |
| TypeScript type checking | PASS |
| Production build | PASS |
| Offline browser acceptance | PASS |
| Windows application acceptance | PASS |

These results represent internal project validation, not third-party certification.

### Real Project Validation

| Project | Python Files | Dependency Edges Before | Dependency Edges After |
|---|---:|---:|---:|
| NovaMira V3 | 257 | 908 | 1710 |
| DepoOptima | 42 | 114 | 154 |

The analyzed projects were preserved without source modifications.

## 5. Additional Projects

### DepoOptima

An offline warehouse route optimization application developed for an academic use case.

Implemented algorithms include:

- S-Shape
- Return
- Midpoint
- Largest Gap
- Aisle-by-Aisle
- Nearest Neighbor
- Nearest Neighbor with 2-opt
- Held-Karp

A documented development stage achieved 158/158 successful tests.

### NovaMira

An independent AI-assisted digital content automation prototype exploring:

- React and TypeScript interfaces
- Python and FastAPI backend development
- PostgreSQL
- Docker
- FFmpeg-based media processing
- Human-controlled content approval workflows

## 6. Tools and Technologies

| Category | Technologies |
|---|---|
| AI-assisted development | ChatGPT, Codex |
| Backend | Python, FastAPI, Node.js |
| Frontend | React, TypeScript, JavaScript, Vite |
| Database | PostgreSQL |
| Development environment | VS Code, PowerShell, Git |
| Testing | Python unittest, Node.js regression tests |
| Integrity verification | SHA-256 |
| Packaging and infrastructure | Windows, Docker |
| Media automation | FFmpeg |

## 7. Engineering Principles

- Specifications before implementation.
- Evidence before acceptance.
- Independent validation beyond existing tests.
- Root cause correction instead of superficial fixes.
- Explicit human approval for critical decisions.
- Reproducible checkpoints and documented results.
- Clear separation between demonstrations and real project data.
- No unauthorized source code modifications.
- No unsupported claims of production readiness.

## 8. Current Scope and Limitations

This methodology has been applied to independent, human-supervised software development projects.

It does not currently represent an unattended multi-agent production orchestration system or a large-scale commercial deployment.

Areas for further development include:

- Parallel agent orchestration
- MCP server development
- Agent evaluation frameworks
- Production observability
- CI/CD integration
- Cloud-native deployment

MIP V0.9 RC2 with MASTER19 corrections remains the latest documented development checkpoint.

## 9. Repository Purpose

This public repository is a technical portfolio and methodology write-up.

Proprietary application source code, private project data, credentials, and internal configuration files are intentionally excluded.

## 10. Author

**Yavuz Özmetin**  
AI-Assisted Software Development & Project Coordination  
Mutina Medya — Türkiye

- GitHub: https://github.com/mutinamedya
- LinkedIn: https://www.linkedin.com/company/mutina-medya
- Email: mutinamedya@gmail.com

© 2026 Yavuz Özmetin | Mutina Medya
