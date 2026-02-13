# constraint-compliance-assessor

## Purpose

The **constraint-compliance-assessor** is an ObjectiveAI function that evaluates the constraint compliance and risk profile of a candidate software library within a specific project context. It answers the critical question: *"Can we actually use this library, and what risks do we take on if we do?"*

This function goes beyond abstract library quality metrics to assess concrete admissibility within real-world engineering contexts.

## How It Works

The function accepts two inputs:
- **library**: A text description of the candidate library (documentation, README, package details)
- **context**: The project's technical environment (project type, industry, deployment model, security level, timeline)

It returns a single score from **0.0 to 1.0** representing compliance and risk:
- **0.0-0.2**: Hard constraint violation (GPL in proprietary, HIPAA non-compliance, critical CVE, deployment incompatibility)
- **0.2-0.4**: Multiple risk factors (large footprint in security context, single maintainer, known vulnerabilities)
- **0.4-0.6**: Moderate risk (some dependencies, moderate maintenance, constraints satisfied)
- **0.6-0.8**: Low risk (appropriate footprint, active maintenance, constraints satisfied)
- **0.8-1.0**: Minimal risk (minimal dependencies, excellent maintenance, constraints exceeded)

## Evaluation Dimensions

### 1. Hard Constraint Compliance (Circuit-Breaker)
Detects binary disqualifiers that make libraries completely unusable:
- **Licensing**: GPL/AGPL in proprietary contexts, license tree conflicts
- **Regulatory**: HIPAA (healthcare), PCI-DSS/SOC2 (finance), GDPR (privacy)
- **Security**: Unpatched critical CVEs, compromised supply chains
- **Deployment**: Incompatibility with serverless, air-gapped, or embedded environments

### 2. Dependency Footprint
Assesses the true cost of the dependency tree:
- Transitive dependency count and quality
- Maintained vs. abandoned dependencies
- Bundle size and runtime cost impact
- Functionality-to-weight ratio

### 3. Maintenance & Community Health
Evaluates long-term sustainability:
- Recent maintenance activity and release cadence
- Maintainer breadth (bus factor risk)
- Community size and ecosystem
- Corporate backing (positive or risk factors)
- Backward compatibility practices

## Use Cases

1. **Library selection in regulated industries**: Ensure HIPAA/PCI-DSS/GDPR compliance before other considerations
2. **Open-source license auditing**: Flag licensing risks in dependency trees
3. **Supply chain security review**: Assess security posture and build pipeline integrity
4. **Migration risk assessment**: Evaluate replacement library candidates
5. **Automated CI/CD gates**: Block introduction of non-compliant dependencies
6. **Vendor evaluation**: Assess commercial open-source relationships

## Key Features

- **Context-aware evaluation**: The same library can score differently in different contexts
- **Circuit-breaker mechanism**: Hard constraint violations override other strengths
- **Multi-dimensional assessment**: Considers compliance, dependencies, and maintenance together
- **Actionable output**: Single score directly guides adoption decisions

## Philosophy

The constraint-compliance-assessor embodies **pragmatic gatekeeping**. It does not judge whether a library is "good" in the abstract—it judges whether a library is *admissible and safe* in a specific context. It prioritizes constraints that are binary and non-negotiable before considering risks that are continuous and manageable.

Like a pre-flight checklist, it doesn't tell you if your destination is worth visiting. It tells you whether the plane is safe to fly.
