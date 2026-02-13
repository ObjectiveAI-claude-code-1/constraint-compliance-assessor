# Constraint Compliance Assessor: Key Evaluation Tasks

The constraint-compliance-assessor requires exactly 3 evaluation tasks to fulfill its mission of assessing whether a library is admissible and safe within a specific project context. These tasks represent the three fundamental dimensions of evaluation described in the essay: hard constraint compliance, dependency footprint risk, and maintenance/community health.

## Task 1: Hard Constraint Compliance Assessment

**Purpose:** Evaluate whether the library violates any hard constraints that would categorically disqualify it from use in the given project context. This is the circuit-breaker task—the task that can drive the overall score toward 0.0 regardless of excellence in other dimensions.

**What it evaluates:**

This task must assess four categories of binary disqualifiers:

1. **Licensing Compatibility**: Does the library's license (or any of its transitive dependencies' licenses) conflict with the project's distribution model? Specifically:
   - Copyleft licenses (GPL, AGPL) in proprietary contexts
   - AGPL in SaaS contexts where network interaction triggers copyleft obligations
   - License compatibility issues in the dependency tree (e.g., Apache 2.0 + GPLv2 conflicts)
   - Dual licensing traps where the open-source option is unusable

2. **Regulatory Compliance**: Does the library meet the regulatory requirements imposed by the project's industry and use case?
   - HIPAA compliance for healthcare contexts (encryption, audit logging, BAA support for PHI handling)
   - PCI-DSS and SOC2 compliance for financial/payment contexts
   - GDPR compliance for privacy-sensitive contexts (data minimization, deletion, portability, no unauthorized third-party data transmission)
   - Industry-specific regulations (FedRAMP for government, ITAR for defense)

3. **Security Posture**: Does the library have critical security vulnerabilities or inadequate security practices?
   - Known critical CVEs (Common Vulnerabilities and Exposures) that are unpatched
   - Lack of required security audits in high-assurance contexts
   - Supply chain integrity issues (compromised builds, unverifiable build pipelines)
   - Security practices inappropriate for the project's security requirements

4. **Deployment Model Compatibility**: Can the library actually run in the target deployment environment?
   - Serverless incompatibility (large cold-start times, excessive binary size, local filesystem dependencies)
   - Air-gapped environment incompatibility (requires internet connectivity for licensing, telemetry, or dependency resolution)
   - Container incompatibility (hard OS-level dependencies, specific kernel version requirements, system library dependencies)
   - Platform-specific limitations that prevent deployment

**Key evaluation principles:**

- This is binary disqualification logic. A violation in any category should signal HIGH (constraint violation detected).
- The evaluation must be **context-aware**: the same AGPL license is LOW (no violation) in an open-source project context and HIGH (violation) in a proprietary SaaS context.
- The task must reason about transitive dependencies, not just the library itself.
- The output should capture whether any hard constraint is violated, which will trigger the circuit-breaker in the aggregation logic.

**Expected behavior:**

- **LOW**: No hard constraints are violated. The library's licensing is compatible with the project type, it meets all applicable regulatory requirements, has no critical security issues, and can be deployed in the target environment.
- **HIGH**: At least one hard constraint is violated. The library is legally incompatible, regulatorily non-compliant, has critical unpatched vulnerabilities, or cannot run in the deployment environment. This should drive the overall score toward 0.0–0.2 range.

---

## Task 2: Dependency Footprint and Risk Assessment

**Purpose:** Evaluate the "weight" and risk profile that the library brings through its dependency tree. This task assesses whether adopting the library means adopting an acceptable or problematic dependency ecosystem.

**What it evaluates:**

1. **Transitive Dependency Count**: How many total dependencies (direct + indirect) does this library introduce?
   - Large dependency trees (50+ transitive dependencies) increase attack surface, update burden, and conflict potential
   - The count should be evaluated relative to the functionality provided
   - Context matters: a frontend bundle-size-sensitive context has different thresholds than a backend service

2. **Dependency Quality and Health**: What is the quality profile of the dependencies?
   - Are dependencies actively maintained or abandoned? (Last update date, issue responsiveness)
   - Are they well-known, trusted packages or obscure utilities with unknown provenance?
   - What is the dependency tree depth? (Shallow trees are more manageable than deeply nested ones)
   - Are there dependencies with their own licensing or security issues?

3. **Bundle and Runtime Cost**: What is the performance impact of the dependency footprint?
   - Bundle size impact for frontend contexts (JavaScript bundle bloat affecting load times)
   - Memory footprint for memory-constrained environments (mobile, embedded, serverless)
   - Cold start impact for serverless architectures
   - Startup time impact for applications with strict latency requirements

4. **Functionality-to-Weight Ratio**: Is the dependency cost proportionate to the value delivered?
   - A comprehensive framework with 100 dependencies may be justified
   - A date formatting utility with 50 dependencies is almost certainly not
   - Does the library pull in massive dependencies to use a tiny fraction of their functionality?

**Key evaluation principles:**

- This is risk quantification, not binary disqualification. More dependencies = more risk, but not automatic rejection.
- **Context-sensitivity is critical**: A 2MB dependency is acceptable in a backend service but may be prohibitive in a frontend application with bundle size constraints.
- The task should evaluate the *proportionality* of the footprint to the functionality.
- The evaluation should consider both quantity (count) and quality (health, reputation) of dependencies.

**Expected behavior:**

- **LOW**: Minimal dependency footprint appropriate to functionality. Few, well-maintained, reputable dependencies. Acceptable performance impact for the context. Good functionality-to-weight ratio.
- **HIGH**: Excessive dependency footprint creating significant risk. Many dependencies, poor quality dependencies, unacceptable performance impact for the context, or poor functionality-to-weight ratio.

---

## Task 3: Maintenance and Community Health Assessment

**Purpose:** Evaluate the library's probability of continued existence, maintenance, and support over the lifetime of the project. This task assesses whether adopting the library means entering into a healthy, sustainable relationship.

**What it evaluates:**

1. **Maintenance Activity and Responsiveness**: Is the library actively maintained?
   - Recent commit activity and release cadence
   - Issue triage and responsiveness (Are bugs acknowledged? Are PRs reviewed?)
   - Time since last commit/release (accounting for "complete" vs. "abandoned" distinction)
   - Ratio of open issues to resolved issues

2. **Maintainer Breadth and Bus Factor**: What is the risk of abandonment?
   - Single maintainer vs. team maintenance vs. organizational backing
   - Number of active contributors (bus factor: how many people can disappear before the project stalls?)
   - Organizational backing (company, foundation) providing institutional continuity
   - Track record of maintainer(s)—have they abandoned previous projects?

3. **Community Size and Ecosystem Health**: What support infrastructure exists?
   - Size of user base (GitHub stars, npm downloads, package manager stats)
   - Ecosystem richness (plugins, extensions, integrations)
   - Community support availability (Stack Overflow questions/answers, Discord/Slack communities, documentation quality)
   - Third-party resources (tutorials, courses, blog posts)

4. **Stability and Backward Compatibility**: How well does the library manage change?
   - Semantic versioning adherence (Are breaking changes confined to major versions?)
   - Frequency and nature of breaking changes
   - Quality of migration paths (migration guides, automated tools)
   - Stability culture (prioritizes compatibility vs. embraces rapid evolution)

5. **Corporate Backing Evaluation**: If corporately backed, is this a strength or risk?
   - Positive: Funding, dedicated engineering, long-term commitment
   - Negative: Risk of strategic pivots, acquisition changes, sunsetting when no longer serves sponsor
   - Ideal: Corporate backing + healthy independent community

**Key evaluation principles:**

- This evaluates **sustainability risk**, not current quality. A well-designed library with a single maintainer is a higher long-term risk than a less polished library with 10 active contributors.
- **Context matters**: A 2-week prototype has different maintenance requirements than a 10-year production system.
- The task must distinguish "no recent commits because complete and stable" from "no recent commits because abandoned."
- Corporate backing is neither automatically positive nor negative—the task must evaluate the specific corporate relationship.

**Expected behavior:**

- **LOW**: Poor maintenance health. Single maintainer, minimal community, infrequent or no maintenance activity, frequent breaking changes without migration paths, or concerning corporate backing dynamics.
- **HIGH**: Strong maintenance health. Multiple active maintainers, vibrant community, responsive maintenance, good stability practices, and either strong organizational backing or healthy independent community (or both).

---

## Aggregation Strategy

These three tasks combine to produce the final 0.0–1.0 score through **multiplicative aggregation** that implements the circuit-breaker:

1. **Task 1 (Hard Constraints)** acts as a gate: If HIGH (constraint violation), it multiplicatively reduces the final score toward 0.0–0.2 range.

2. **Task 2 (Dependency Footprint)** and **Task 3 (Maintenance Health)** contribute to the overall risk profile when constraints are satisfied.

3. The aggregation ensures that excellence in Tasks 2 and 3 cannot compensate for a violation in Task 1, but when Task 1 shows LOW (no violations), Tasks 2 and 3 determine whether the library scores in the 0.2–0.4 (risky), 0.4–0.6 (moderate), 0.6–0.8 (solid), or 0.8–1.0 (exceptional) range.

This three-task structure captures the essay's philosophy: **First, ensure the library is legally and technically admissible. Then, assess the risk it brings. Finally, evaluate whether it will survive the relationship.**
