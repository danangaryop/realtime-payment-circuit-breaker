# Real-Time Payment Circuit Breaker & Maker-Checker Control

## 📌 Overview
In real-time payment ecosystems (e.g., instant bank transfers, real-time clearing rails), upstream network degradation or external partner anomalies can quickly cause high transaction failure rates, reconciliation mismatches, and customer complaints. 

This blueprint outlines a **Payment Circuit Breaker ("Panic Button")** architecture that combines automated anomaly alerting with a governed **Maker-Checker approval workflow** to dynamically toggle `INCOMING` and `OUTGOING` payment channels without requiring code deployments or manual engineering intervention.

---

## 🎯 Problem Statement
1. **Slow Incident Mitigation:** Relying on manual escalation to engineering teams during payment rail disruptions delays mitigation and increases failed transactions.
2. **Governance & Audit Risk:** Allowing a single operator to disable or enable live payment channels creates operational risk and fails financial audit compliance requirements.
3. **Lack of Granular Control:** Disabling an entire payment service when only one direction (`INCOMING` or `OUTGOING`) is degraded unnecessarily blocks healthy customer transactions.

---

## 🏗 System Architecture & Workflow

```mermaid
flowchart TD
    A[Payment Monitoring / Splunk / Kibana] -->|Anomaly Detected| B[Webhook Alert Service]
    B -->|Instant Notification| C[Operations Team - Google Workspace / Slack]
    C -->|1. Submit Toggle Request| D[Control Dashboard - Maker]
    D -->|Direction: INCOMING/OUTGOING<br/>Action: DISABLE/ENABLE + Reason| E{Approval Engine}
    E -->|2. Request Approval| F[Operations Lead - Checker]
    F -->|Approve| G[Payment Gateway Config API]
    G -->|Update Routing State| H[(Redis / Config Store)]
    H -->|Enforce Rule in Real-Time| I[Real-Time Payment Switch]
    E -->|Audit Log| J[(Immutable Audit Trail DB)]
```

---

## 🔐 Key Product & Technical Guardrails
* **Granular Traffic Direction Control:** Operators can independently toggle `INCOMING` or `OUTGOING` traffic based on where the anomaly occurs.
* **Strict Maker-Checker Segregation:** The user who initiates a channel state change (`Maker`) cannot approve their own request (`Checker`), ensuring compliance with banking operational standards.
* **Mandatory Reason & Audit Logging:** Every state change requires a structured incident reason and timestamp, logged immutably for regulatory audits.
* **Idempotent API Execution:** State updates use idempotency keys to prevent duplicate toggles or race conditions during high-stress incidents.

---

## 🔌 API Contract & Webhook Examples

### 1. Automated Anomaly Alert Payload (Webhook to Workspace)
```json
{
  "event_id": "evt_9823749283",
  "timestamp": "2026-10-14T08:15:30Z",
  "severity": "CRITICAL",
  "rail": "REALTIME_TRANSFER",
  "direction": "OUTGOING",
  "metrics": {
    "window_minutes": 5,
    "total_transactions": 420,
    "timeout_rate_percent": 38.5
  },
  "recommended_action": "REVIEW_AND_CIRCUIT_BREAK"
}
```

### 2. Channel Toggle Request (`POST /api/v1/channels/circuit-breaker`)
```json
{
  "request_id": "req_cb_20261014_01",
  "idempotency_key": "idem_772199a8b",
  "rail": "REALTIME_TRANSFER",
  "direction": "OUTGOING",
  "target_state": "DISABLED",
  "reason_code": "UPSTREAM_TIMEOUT_SPIKE",
  "notes": "Upstream clearing partner timeout > 35% in the last 5 mins.",
  "maker_id": "ops_user_104"
}
```

---

## 📈 Expected Operational Impact
* **Faster Mean Time to Mitigate (MTTM):** Cuts channel isolation time from tens of minutes (manual engineering escalation) to under 2 minutes via self-service operations control.
* **Zero Unauthorized Changes:** Enforces 100% dual-control approval and audit traceability for critical payment switches.
