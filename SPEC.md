Evaluate constraint compliance and risk profile of a candidate software library.

Input:
- library: Candidate library description (text, image, audio, video, or multimodal composite)
- context: Project technical environment, team skills, constraints, timeline, integration requirements

Evaluate on these dimensions (with CIRCUIT-BREAKER MECHANISM for hard constraint violations):
1. Constraint Compliance (CRITICAL): Hard constraints that could make library unusable:
   - Licensing: GPL in proprietary product? AGPL in SaaS? License compatibility with existing dependencies?
   - Regulatory: HIPAA for healthcare? SOC2/PCI-DSS for finance? GDPR for privacy? Non-compliance is binary disqualification.
   - Security: Security audit status? Known vulnerabilities? Supply-chain-sensitive contexts require audit evidence.
   - Deployment Model: Serverless, air-gapped, containerized compatibility?
   HARD CONSTRAINT VIOLATIONS MUST DRIVE SCORE TOWARD 0.0 REGARDLESS OF OTHER STRENGTHS.
2. Dependency Footprint: True cost of dependency tree. Transitive dependency count, dependency quality (maintained vs abandoned), supply chain security risk, bundle/runtime cost, functionality-to-weight ratio.
3. Maintenance & Community Health: Will library be alive and maintained? Maintenance activity, maintainer breadth (team vs single-person bus factor), community size, corporate backing, responsiveness, backward compatibility.

Output: A single float from 0.0 to 1.0 representing constraint compliance and risk:
- 0.0-0.2: Hard constraint violation (GPL in proprietary, HIPAA non-compliance, critical security issue, deployment incompatibility)
- 0.2-0.4: Multiple risk factors (large footprint in security context, single maintainer, known vulnerabilities)
- 0.4-0.6: Moderate risk (some dependencies, moderate maintenance, constraints OK)
- 0.6-0.8: Low risk (appropriate footprint, active maintenance, constraints satisfied)
- 0.8-1.0: Minimal risk (minimal dependencies, excellent maintenance, constraints exceeded, security audit passed)