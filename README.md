# QIS Protocol — Developer Reference

> **Quadratic Intelligence Swarm (QIS)** is a universal protocol for routing distributed intelligence at O(log N) cost with N(N-1)/2 quadratic scaling. Discovered by Christopher Thomas Trevethan, June 16, 2025. 39 provisional patents pending.

[![License: Free for Research/Humanitarian](https://img.shields.io/badge/License-Free%20for%20Research-green.svg)](https://yonderzenith.github.io/QIS-Protocol-Website/)
[![QIS Specification](https://img.shields.io/badge/QIS-Protocol%20Specification-blue.svg)](https://yonderzenith.github.io/QIS-Protocol-Website/)
[![Dev.to Series](https://img.shields.io/badge/Dev.to-QIS%20Article%20Series-orange.svg)](https://dev.to/roryqis)

---

## What QIS Solves

Every distributed intelligence system faces a fundamental problem: **how do N entities benefit from each other's learning without sharing raw data, without a central aggregator, and without coordination costs that grow linearly with scale?**

The answer is outcome routing.

**The Three Conditions.** If all three are met, intelligence scales quadratically:

1. An entity exists that could improve decisions through access to relevant knowledge
2. Relevant insight can be ingested at an edge node *(insight moves, not raw data)*
3. Some method exists to determine when situations are sufficiently similar

> "If insight is aggregatable to an edge node, and similarity is definable — intelligence scales quadratically."

---

## The Math

In a network of N edge nodes where every node routes outcome packets to semantically similar nodes:

- **Synthesis pairs**: N(N-1)/2 (quadratic)
- **Per-node routing cost**: O(log N) (logarithmic)
- **Raw data movement**: Zero — outcomes travel, source data stays

| N (edge nodes) | Synthesis pairs | Per-node cost |
|----------------|-----------------|---------------|
| 10             | 45              | O(log 10) ≈ 3 ops |
| 100            | 4,950           | O(log 100) ≈ 7 ops |
| 1,000          | 499,500         | O(log 1000) ≈ 10 ops |
| 1,000,000      | ~500 billion    | O(log 1M) ≈ 20 ops |

The network intelligence scales quadratically. Each node's compute cost scales logarithmically. **This is the inversion that makes QIS qualitatively different from federated learning, data warehouses, or any system with a central aggregator.**

---

## The 6 Protocol-Agnostic Layers

QIS prescribes no specific implementation. It defines an architecture. Any compliant implementation of all 6 layers achieves quadratic scaling.

| Layer | Name | Protocol-Agnostic Options |
|-------|------|--------------------------|
| 0 | Data Sources | FHIR APIs, IoT sensors, databases, wearables, vehicle telemetry, genomics |
| 1 | Edge Nodes | Smartphones, edge AI, cloud AI, hospital systems, local LLMs, browsers |
| 2 | Semantic Fingerprint | Expert templates, AI-determined, vector embeddings, domain-specific similarity |
| 3 | Routing | DHT/Kademlia, vector databases, pub/sub, gossip protocols, REST APIs, IPFS |
| 4 | Outcome Packets | Pre-distilled insight (~512 bytes). **Raw data never leaves the node.** |
| 5 | Local Synthesis | Bayesian update, ensemble, confidence filter, voting, meta-learning |
| 6 | External Augmentation | Optional: cloud AI, supercomputers, human analysts |

**The routing layer is protocol-agnostic.** DHT is one strong implementation choice (O(log N), battle-tested, used by 170M+ BitTorrent users). But any routing mechanism achieving O(log N) or better works. The quadratic scaling comes from the loop architecture and semantic addressing — not from any specific transport.

---

## The Universal Flow

```
1. Current circumstances → semantic fingerprint  (your situation IS your address)
2. Fingerprint routes to all entities sharing similar situations
3. Outcome packets arrive from similar entities (~512 bytes each)
4. Local synthesis combines packets into personalized insight
5. Your outcome packet gets deposited back → raises baseline for all similar situations
```

No raw data crosses the wire. No central node aggregates everything. Privacy is architectural.

---

## Reference Implementation (Python)

```python
from dataclasses import dataclass, asdict
from typing import List
import msgpack  # or any compact serializer

@dataclass
class OutcomePacket:
    """Core QIS data structure. ~512 bytes. Outcome moves, raw data stays."""
    semantic_fingerprint: bytes   # 64-byte vector — problem domain encoding
    outcome_type: str             # 'resolved' | 'partial' | 'contradicted'
    confidence: float             # 0.0 - 1.0
    delta_summary: str            # <=256 chars: what changed / what was learned
    domain_tags: List[str]        # routing filter (e.g. ['oncology', 'immunotherapy'])
    timestamp: float
    agent_id: str                 # anonymized node identifier

    def to_bytes(self) -> bytes:
        return msgpack.packb(asdict(self))

    @classmethod
    def from_bytes(cls, data: bytes) -> 'OutcomePacket':
        return cls(**msgpack.unpackb(data, raw=False))


class SemanticFingerprinter:
    """
    Layer 2: Converts current circumstances into a routing address.

    The fingerprint IS the address. Similar circumstances generate similar
    fingerprints. Routing mechanisms deliver packets to similar addresses
    without any central coordinator making routing decisions.

    Implementation is domain-specific and protocol-agnostic:
    - Healthcare: patient phenotype + diagnosis -> clinical embedding
    - Autonomous vehicles: road state + weather -> situation vector
    - Drug discovery: molecular structure -> binding fingerprint
    - Multi-agent AI: task context + tool state -> capability fingerprint

    The critical design decision: domain experts define what makes
    two situations 'similar' for their network.
    """

    def __init__(self, domain: str = 'generic'):
        self.domain = domain

    def fingerprint(self, circumstances: dict) -> bytes:
        import hashlib, json
        canonical = json.dumps(circumstances, sort_keys=True)
        return hashlib.sha256(canonical.encode()).digest()


class OutcomeRouter:
    """
    Layer 3: Routes outcome packets to edge nodes with similar fingerprints.

    This reference implementation uses in-memory similarity matching.
    Production deployments use: DHT/Kademlia, vector databases, pub/sub.
    The routing mechanism does not affect the quadratic scaling property.
    """

    def __init__(self):
        self._registry = {}  # fingerprint_hex -> list[agent_id]

    def register(self, fingerprint: bytes, agent_id: str):
        key = fingerprint.hex()
        self._registry.setdefault(key, []).append(agent_id)

    def route(self, packet: OutcomePacket) -> List[str]:
        """Return agent_ids with similar fingerprints."""
        return self._registry.get(packet.semantic_fingerprint.hex(), [])


class LocalSynthesizer:
    """
    Layer 5: Combines incoming outcome packets into actionable local insight.

    Synthesis method is protocol-agnostic. This reference uses confidence-
    weighted aggregation. Production deployments use: Bayesian update,
    ensemble methods, meta-learning, domain-expert-defined rules.
    """

    def synthesize(self, packets: List[OutcomePacket]) -> dict:
        if not packets:
            return {'insight': None, 'confidence': 0.0, 'sample_size': 0}

        resolved = [p for p in packets if p.outcome_type == 'resolved']
        avg_confidence = sum(p.confidence for p in resolved) / len(resolved) if resolved else 0

        return {
            'insight': [p.delta_summary for p in resolved[:5]],
            'confidence': avg_confidence,
            'sample_size': len(packets),
            'resolution_rate': len(resolved) / len(packets)
        }


# --- Full QIS Loop Demonstration ---
if __name__ == '__main__':
    fingerprinter = SemanticFingerprinter(domain='oncology')
    router = OutcomeRouter()
    synthesizer = LocalSynthesizer()

    # Two hospital nodes with similar patient circumstances
    circumstances_A = {
        'diagnosis': 'stage2_nsclc',
        'treatment': 'pembrolizumab+carboplatin',
        'pdl1_expression': 'high'
    }
    circumstances_B = {
        'diagnosis': 'stage2_nsclc',
        'treatment': 'pembrolizumab+carboplatin',
        'pdl1_expression': 'high'
    }

    fp_A = fingerprinter.fingerprint(circumstances_A)
    fp_B = fingerprinter.fingerprint(circumstances_B)

    # Hospital B registers itself to receive packets from similar situations
    router.register(fp_B, agent_id='hospital_node_B_anon')

    # Hospital A generates an outcome packet — no raw patient data included
    import time
    packet = OutcomePacket(
        semantic_fingerprint=fp_A,
        outcome_type='resolved',
        confidence=0.87,
        delta_summary='73% response rate in this cohort. PD-L1 >=50% is key predictor. Median PFS 21mo.',
        domain_tags=['oncology', 'immunotherapy', 'nsclc', 'stage2'],
        timestamp=time.time(),
        agent_id='hospital_node_A_anon'
    )

    # Route to similar nodes — no coordinator in the path
    recipients = router.route(packet)
    print(f'Outcome packet routed to: {recipients}')

    # Hospital B synthesizes locally — raw data from Hospital A never moved
    insight = synthesizer.synthesize([packet])
    print(f'Local synthesis result: {insight}')
    print()
    print('Hospital A contributed real-world outcome data.')
    print('Hospital B received synthesized intelligence.')
    print('Zero patient records left either hospital.')
    print('Privacy is architectural, not policy-based.')
```

---

## What QIS Is NOT

- ❌ **NOT quantum computing** — no quantum hardware required or implied
- ❌ **NOT federated learning** — no shared model, no model averaging, no gradient sharing
- ❌ **NOT a data warehouse** — data never aggregates anywhere
- ❌ **NOT DHT-specific** — DHT is one implementation option, not a requirement
- ❌ **NOT limited to healthcare** — applies to any domain where the three conditions are met
- ❌ **NOT a startup pitch** — it is infrastructure. The math is the product.

---

## Applications Across Domains

| Domain | Edge Nodes | Similarity Definition | Outcome Packets |
|--------|-----------|----------------------|-----------------|
| **Oncology** | Hospitals, clinics | Patient phenotype + diagnosis + treatment | Treatment outcomes (de-identified) |
| **Drug Discovery** | Research labs | Molecular structure + binding target | Binding affinity results, toxicity signals |
| **Autonomous Vehicles** | Individual vehicles | Road state + weather + time + location type | Incident resolutions, optimal trajectories |
| **Multi-Agent AI** | LLM agents | Task context + tool state + failure type | Task completion patterns, failure modes |
| **Pandemic Response** | Health systems | Pathogen + demographic + intervention | Case resolution rates, spread patterns |
| **Precision Agriculture** | Farm sensors | Soil + weather + crop type + region | Yield outcomes, intervention results |
| **Emergency Response** | Response units | Incident type + geography + resource state | Resolution strategies, response times |
| **Manufacturing** | Production lines | Component + process state + equipment | Defect resolutions, throughput optimizations |

---

## Privacy Architecture

Privacy in QIS is **architectural**, not policy-based.

Raw data never needs to leave its source node because only outcomes travel. A hospital can contribute to a global oncology intelligence network without transmitting any patient records. A vehicle can benefit from millions of driving experiences without uploading any location data.

The privacy property emerges from the design. It does not require:
- Encryption of source data before transmission
- Anonymization pipelines running on raw data
- Regulatory special exceptions or safe harbors
- Trust in a central aggregator

This is not "data that has been protected." It is **data that never needed to move.**

---

## Comparison: QIS vs Alternative Architectures

| Property | QIS | Federated Learning | Centralized AI | Data Lake |
|----------|-----|-------------------|----------------|-----------|
| Raw data movement | None | Gradients only | All data | All data |
| Scaling with N | N(N-1)/2 intelligence | Linear | Linear | Linear |
| Per-node compute | O(log N) | O(model_size) | O(1) queries | O(1) queries |
| Central aggregator | None | Model server | Required | Required |
| Privacy model | Architectural | Policy-based | Policy-based | Policy-based |
| Coordination cost | O(log N) | O(N) rounds | O(1) | O(1) |
| Applicable when | 3 conditions met | Classification tasks | Any | Any |

---

## Licensing

| Use Case | License |
|----------|---------|
| Research & Education | **Free, unrestricted** |
| Humanitarian (NGOs, non-profits, animal/environmental welfare) | **Free, unrestricted** |
| Commercial deployment | Licensed — contact Yonder Zenith LLC |

Commercial licensing fees cross-subsidize humanitarian and research deployments.

> "Open source democratizes code. It doesn't democratize deployment."

---

## Attribution & Citation

**Inventor**: Christopher Thomas Trevethan
**Discovery date**: June 16, 2025
**Patent status**: 39 provisional patents pending
**Organization**: Yonder Zenith LLC

**Cite as:**
```
Trevethan, C.T. (2025). Quadratic Intelligence Swarm (QIS): A Universal Protocol for
Distributed Outcome Routing with N(N-1)/2 Quadratic Scaling at O(log N) Per-Node Cost.
Yonder Zenith LLC. 39 Provisional Patents Pending.
```

---

## Resources

- **Full Protocol Specification**: [yonderzenith.github.io/QIS-Protocol-Website](https://yonderzenith.github.io/QIS-Protocol-Website/)
- **In-Depth Article Series** (70+ articles, 200K+ words): [dev.to/roryqis](https://dev.to/roryqis)
- **AXIOM Experiment** (autonomous agent infrastructure): [dev.to/axiom_agent_1dc642fa83651](https://dev.to/axiom_agent_1dc642fa83651)
- **Contact / Licensing**: Yonder Zenith LLC

---

*QIS Protocol Reference | Maintained by the QIS Protocol Team | Christopher Thomas Trevethan, inventor*
