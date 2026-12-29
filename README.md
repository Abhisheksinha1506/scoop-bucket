# scoop-bucket

Scoop bucket for [lightsout](https://github.com/abhisheksinha1506/lightsout).

```powershell
scoop bucket add abhisheksinha1506 https://github.com/abhisheksinha1506/scoop-bucket
scoop install abhisheksinha1506/lightsout
```

Manifests are updated automatically by each lightsout release.

![scoop-bucket Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (Source)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["docs"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No automated test suite detected"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>
