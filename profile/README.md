<div align="center">
  <img src="https://raw.githubusercontent.com/immune-medcloud/.github/main/assets/Immune-Medcloud-Logo-Small.png" width="110" alt="MedCloud Logo" />
  <h1>MedCloud</h1>
  <p><b>Zero-downtime clinical booking and teleconsultation platform engineered to survive cloud provider outages.</b></p>
</div>

---

### Business Context & Objectives

Clinical networks cannot afford appointment blackouts or teleconsultation drops during regional cloud outages, nor can they remain locked into a single hyperscaler. **MedCloud** solves both constraints with a portable, multi-cloud active-passive architecture designed around measurable continuity and cost targets:

* **Service Continuity:** Maintain patient booking and triage access across a full primary cloud failure without manual database reconstruction.
* **Zero Vendor Lock-In:** Decouple application workloads from cloud-specific runtimes using managed Kubernetes (**AKS** / **EKS**) and modular **OpenTofu**.
* **FinOps Discipline:** Deliver near-instant recovery via a **Warm Standby** topology (~$0.29/hr combined; ~$62/mo primary + ~$148/mo standby 24/7) instead of doubling spend with an Active-Active footprint.

---

### Architecture & Recovery Metrics

| Role | Cloud & Region | Compute & Edge | Managed Database | Target SLA |
| :--- | :--- | :--- | :--- | :--- |
| **Primary (Active)** | Azure (`spaincentral`) | AKS + Standard LB / WAF | Azure PostgreSQL Flexible Server (`wal_level=logical`) | **99.95%** Availability |
| **Secondary (Warm Standby)** | AWS (`eu-south-2`) | EKS + NLB / WAF | Amazon RDS for PostgreSQL (`rds.logical_replication=1`) | **RPO < 1s** / **RTO < 90s** |

* **Data Replication:** Asynchronous PostgreSQL Logical Replication (`PUBLICATION` → `SUBSCRIPTION` over TLS) streams committed appointments in real time (**RPO = 0** on planned switchover, **< 1s** on hard crash).
* **Fenced Failover:** Global DNS health checks monitor `/healthz` (10s interval), while an automated promotion workflow fences Azure (`default_transaction_read_only = on`, AKS scaled to `0`) before promoting AWS RDS and scaling EKS pods to prevent split-brain corruption.
* **Zero-Secret CI/CD:** GitHub Actions authenticates to Azure Entra ID and AWS IAM via short-lived **OIDC** tokens—no static cloud credentials exist in any repository.

---

### Human Science, Ethics & Data Sovereignty

* **Strict EU / Spanish Jurisdiction (GDPR & LOPDGDD):** Sensitive clinical scheduling metadata (`PHI`/`PII`) never leaves Spanish territory—both Azure (`spaincentral`, Madrid) and AWS (`eu-south-2`, Aragón) keep primary storage and WAL replication streams inside Spain.
* **Ethical vs. Economic Balance:** Running a 24/7 Hot Active-Active multi-cloud cluster diverts healthcare funds into idle duplicate compute, whereas a Cold Backup risks multi-hour outages that delay patient care. **Warm Standby** preserves clinical safety (< 90s recovery) at a fraction of Active-Active cost.

---

### Repositories

* [`medcloud-bootstrap`](https://github.com/immune-medcloud/medcloud-bootstrap) — GitHub Org setup, branch policies, and Azure/AWS OIDC federation
* [`medcloud-infra`](https://github.com/immune-medcloud/medcloud-infra) — Modular OpenTofu stacks, DB replication SQL, and fenced DR failover workflows
* [`medcloud-app`](https://github.com/immune-medcloud/medcloud-app) — FastAPI clinical booking portal, `/healthz` chaos probe, and portable K8s manifests