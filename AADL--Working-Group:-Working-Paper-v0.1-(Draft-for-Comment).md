
# AADL: AI Agent Decision Logging Protocol
## Working Paper v0.1 (Draft for Comment)

> **Status:** Early Draft | Last Updated: January 2025  
> **Purpose:** Define open protocol for governance-grade AI agent decision logging  
> **License:** Apache 2.0 (specification), MIT (reference implementations)

---

## Executive Summary

AADL (AI Agent Decision Logging) is an open protocol for logging AI agent decisions in a governance-grade format. It provides standardized semantics for:

- **Decision logging**: What optimization dimensions, weights, and trade-offs drove a decision
- **Organizational alignment**: How decisions relate to institutional values
- **Multi-agent coherence**: Whether agent populations remain coordinated
- **Audit trails**: Regulatory-compliant provenance for decision forensics

AADL is designed to **complement existing standards**:
- Exports to **OpenTelemetry** format (infrastructure observability)
- Extends **AGNTCY** conventions (agent identity)
- Aligns with **OWASP AOS** (security)

**⚠️ This is a working draft.** Large portions are unwritten. We're adopting a **Bluetooth-style evolution model**: ship early versions, iterate based on real-world use, maintain backward compatibility where possible.

---

## The Problem

Enterprise AI is moving from single models to multi-agent systems, but no standard exists for:

1. **Decision semantics**: What constitutes a "decision" vs an "action"? How to log optimization dimensions and trade-offs?
2. **Organizational values**: How to track whether agent behavior aligns with institutional priorities?
3. **Multi-agent governance**: How to detect when multiple agents create organizational dissonance?
4. **Regulatory compliance**: How to produce audit trails that satisfy EU AI Act, SEC guidance, etc.?

**Existing standards** (OpenTelemetry, AGNTCY, OWASP AOS) cover infrastructure, identity, and security—but not governance semantics.

---

## AADL's Position in the Standards Landscape

```
┌─────────────────────────────────────────┐
│  AADL (Governance Layer)                │ ← WE'RE BUILDING THIS
│  - Decision semantics                   │
│  - Organizational values                │
│  - Multi-agent coherence                │
└─────────────────────────────────────────┘
              ↓ builds on ↓
┌─────────────────────────────────────────┐
│  AGNTCY + OWASP AOS                     │ ← EXISTS
│  - Agent identity                       │
│  - A2A messaging                        │
│  - Security conventions                 │
└─────────────────────────────────────────┘
              ↓ builds on ↓
┌─────────────────────────────────────────┐
│  OpenTelemetry                          │ ← MATURE
│  - Infrastructure observability         │
└─────────────────────────────────────────┘
```

**Design Principle:** AADL adds governance semantics to the emerging agent stack. It doesn't replace existing standards—it completes them.

---

## Core Concepts (v0.1)

### 1. Decision
A discrete choice made by an agent involving:
- **Optimization dimensions**: Factors considered (e.g., cost, compliance, speed)
- **Weights**: Relative importance of each dimension
- **Trade-offs**: What was deprioritized to prioritize something else

```yaml
decision:
  decision_id: "budget_2024_q1_allocation"
  agent_id: "finance-optimizer-v2.1"
  timestamp: "2024-01-15T14:32:00Z"
  
  optimization_dimensions:
    - dimension: "cost_efficiency"
      weight: 0.87
      target_value: "minimize"
    - dimension: "regulatory_compliance"
      weight: 0.34
      target_value: "maximize"
  
  trade_offs:
    - deprioritized: "compliance_buffer"
      prioritized: "operational_spending"
      magnitude: 0.53
      justification: "Low risk environment, efficiency prioritized"
```

### 2. Organizational Anchor
A persistent institutional value or priority (e.g., "customer trust," "regulatory compliance," "innovation speed").

```yaml
anchor:
  anchor_id: "customer_trust"
  definition: "Prioritize customer data protection and transparency"
  weight: 0.92
  scope: ["all-customer-facing-agents"]
```

### 3. Alignment Score
Measure of how closely an agent's decision aligns with organizational anchors.

```yaml
alignment:
  decision_id: "budget_2024_q1_allocation"
  anchor_id: "customer_trust"
  score: 0.61  # 0.0 = misaligned, 1.0 = perfectly aligned
  contributing_factors:
    - dimension: "regulatory_compliance"
      contribution: +0.34
    - dimension: "cost_efficiency"  
      contribution: -0.21  # Conflict with trust anchor
```

### 4. Dissonance Event
When alignment score falls below threshold, flagging potential governance concern.

```yaml
dissonance:
  event_id: "dis_20240115_001"
  severity: "medium"
  decision_id: "budget_2024_q1_allocation"
  anchor_id: "customer_trust"
  alignment_score: 0.61
  threshold: 0.75
  recommendation: "human_review"
```

---

## What's Defined (v0.1)

✅ Core data structures (Decision, Anchor, Alignment, Dissonance)  
✅ YAML schema for decision logging  
✅ Conceptual integration with OpenTelemetry  
✅ High-level use cases (single-agent, multi-agent, audit)  

---

## What's NOT Defined Yet (To Be Developed)

This is an **incomplete specification**. Critical components requiring community input:

### 1. Protocol Mechanics
❌ Transport layer (HTTP? gRPC? message queue?)  
❌ Discovery protocol (how agents find AADL endpoints)  
❌ Authentication/authorization (how agents prove identity)  
❌ Rate limiting and quotas  

### 2. Query Interface
❌ Query language for decision retrieval (SQL-like? GraphQL?)  
❌ Real-time vs batch query modes  
❌ Aggregation primitives (e.g., "show dissonance over time")  

### 3. Multi-Agent Coordination
❌ Agent-to-agent decision sharing  
❌ Coordination primitives (locks, consensus, conflict resolution)  
❌ Federated decision logging (cross-organization)  

### 4. Governance Features
❌ Policy definition language (how to express "compliance anchor")  
❌ Intervention workflows (when dissonance occurs, what happens?)  
❌ Audit trail export formats (for regulators)  

### 5. Compliance Mapping
❌ EU AI Act requirement mapping  
❌ SEC algorithmic trading guidance  
❌ GDPR right-to-explanation integration  

### 6. Performance & Scale
❌ Storage recommendations (time-series DB? data lake?)  
❌ Retention policies  
❌ Compression/archival strategies  

---

## Evolution Model: Learning from Bluetooth

AADL adopts a **Bluetooth-style evolution** model:

### Bluetooth's Approach
- **v1.0 (1999)**: Basic device pairing, voice calls
- **v2.0 (2004)**: Added Enhanced Data Rate (faster)
- **v4.0 (2010)**: Added Low Energy profile (IoT)
- **v5.0 (2016)**: Added long-range, mesh networking

**Key lesson:** Ship useful subset, iterate based on real deployment, maintain compatibility.

### AADL's Evolution Plan

**v0.1 (Current):** Core decision logging data structures  
**v0.5 (Target Q2 2025):** 
- OpenTelemetry export  
- Basic query interface  
- Single-agent reference implementation  

**v1.0 (Target Q4 2025):**
- Multi-agent coordination primitives  
- Governance policy language  
- Production-ready SDKs (Python, TypeScript)  

**v2.0 (Target 2026):**
- Federated decision logging  
- Advanced dissonance detection  
- Compliance certification framework  

**Compatibility Promise:**
- **Backward compatible** within major versions (v1.x → v1.y)
- **Deprecation period**: 12 months minimum before breaking changes
- **Migration tooling**: Automated upgrade paths where possible

---

## OpenTelemetry Integration (Draft)

AADL decisions export as OpenTelemetry traces:

```python
from opentelemetry import trace
from aadl import DecisionLogger

tracer = trace.get_tracer(__name__)
logger = DecisionLogger(export_format="opentelemetry")

with tracer.start_as_current_span("agent.decision") as span:
    logger.log_decision(
        decision_id="budget_q1",
        optimization_dimensions=[
            {"dimension": "cost", "weight": 0.87},
            {"dimension": "compliance", "weight": 0.34}
        ],
        trade_offs=[
            {"deprioritized": "compliance_buffer", 
             "prioritized": "efficiency",
             "magnitude": 0.53}
        ]
    )
    
    # Automatically adds AADL attributes to OTel span:
    # - aadl.decision_id
    # - aadl.optimization_dimensions
    # - aadl.trade_offs
    # - aadl.anchor_alignment_score
```

**⚠️ Draft:** Exact attribute names and nesting TBD based on OTel Semantic Conventions feedback.

---

## How to Contribute

AADL is **open for contribution**. We need:

1. **Standards experts**: Help align with OpenTelemetry, AGNTCY, OWASP AOS
2. **Enterprise practitioners**: Define governance requirements, compliance needs
3. **Platform builders**: Implement AADL in agent frameworks (LangChain, CrewAI, etc.)
4. **Researchers**: Formalize decision semantics, values alignment theory
5. **Regulatory specialists**: Map to EU AI Act, SEC guidance, industry-specific rules

### Contribution Process (v0.1)

1. **Proposals**: Open GitHub issue with `[PROPOSAL]` tag
2. **Discussion**: Community feedback (2-week comment period)
3. **Draft**: Proposal author drafts spec section
4. **Review**: Technical working group review
5. **Merge**: Consensus approval → merge to main branch

### Working Group Meetings

- **Technical WG**: Bi-weekly (specification development)
- **Community Call**: Monthly (open to all, demos and Q&A)
- **Steering Committee**: Monthly (strategic decisions)

📧 **Join:** [mailing list link]  
💬 **Discuss:** [Discord/Slack link]  
📅 **Calendar:** [meeting schedule link]

---

## Current Status & Roadmap

### Phase 1: Foundation (Now - Q2 2025)
- [ ] Finalize core data structures (Decision, Anchor, Alignment)
- [ ] Draft OpenTelemetry semantic conventions proposal
- [ ] Build reference implementation (Python)
- [ ] 5 enterprise pilot deployments

### Phase 2: Ecosystem (Q2 - Q4 2025)
- [ ] AADL v1.0 specification release
- [ ] Integration with 3+ agent frameworks
- [ ] Query interface specification
- [ ] Governance policy language (basic)

### Phase 3: Production (2026+)
- [ ] Multi-agent coordination primitives
- [ ] Federated logging protocol
- [ ] Compliance certification program
- [ ] Submit to formal standards body (IEEE, ISO)

---

## Frequently Asked Questions

**Q: Why not just extend OpenTelemetry?**  
A: We are! AADL exports to OTel format. But governance semantics require domain-specific data structures (optimization dimensions, anchors) that belong in a dedicated layer.

**Q: How does this relate to AGNTCY?**  
A: AGNTCY provides agent identity; AADL adds decision semantics. They're complementary.

**Q: Is this only for multi-agent systems?**  
A: No. Single-agent systems benefit from governance logging too. But multi-agent scenarios make the need most acute.

**Q: What about privacy/security?**  
A: AADL logs *what* agents decided and *why*, not necessarily *what data* was used. Sensitive data handling follows existing security standards (OWASP AOS, encryption, access controls).

**Q: Is this vendor-neutral?**  
A: Yes. AADL is an open specification. Any vendor can implement it.

**Q: What's the commercial model?**  
A: The *protocol* is open. Commercial platforms (like DAAD) build value-added services on top: dashboards, compliance automation, advanced analytics.

---

## References & Related Work

- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
- [AGNTCY Agent-to-Agent Protocol](https://agntcy.org)
- [OWASP AOS (Agent-Oriented Security)](https://owasp.org)
- [EU AI Act (2024)](https://artificialintelligenceact.eu)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

---

## Acknowledgments

AADL builds on the shoulders of giants:
- **OpenTelemetry community**: Infrastructure observability foundation
- **AGNTCY contributors**: Agent identity and messaging
- **OWASP AOS team**: Security conventions
- **Early enterprise adopters**: Governance requirements and feedback

---

## License

- **Specification**: Apache 2.0 (or CC-BY, TBD by working group)
- **Reference implementations**: MIT
- **Patents**: Contributors agree to royalty-free licensing (TBD: exact patent policy)

---

## Contact

- **GitHub**: [repo link]
- **Email**: aadl-wg@[domain].org
- **Working Group Charter**: [link]
- **Governance Model**: [link]

---

**This is a living document.** Expect significant changes as the working group forms and community input shapes the protocol.

*"The governance layer for enterprise AI—built in the open."*
```

---

These three pieces work together:
1. **Executive summary** → Credibility for working group outreach
2. **X post** → Virality for community building
3. **GitHub paper** → Technical depth for contributors

Want me to refine any section or add specific technical details?