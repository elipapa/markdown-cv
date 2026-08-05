---
layout: cv
title: Dion Avé's CV
---

# >_ Dion Avé

<aside>

Information Security Graduate | Zero Trust IAM & AI-Agent Security Research | Security Operations & GRC

</aside>

---

## >_ Professional Summary

```yaml
dion@resume:~$ whoami --security-profile

profile:
  - Cybersecurity graduate focused on Zero Trust IAM, non-human identities, and AI-agent security
  - Built and evaluated a Proxmox-native research lab using SPIFFE/SPIRE, mTLS, and Envoy RBAC to test whether indirect prompt injection can make a privileged internal agent perform unauthorized backend actions
  - Combines hands-on security engineering with ISO 27001 / GRC knowledge, technical risk assessment, and consulting-style communication
  - Targeting cybersecurity roles where IAM, AI-agent risk, technical validation, and practical control design are applied to real systems
```

---

## >_ Contact details

```yaml
Email: redacted
Phone: +31 (0)6 redacted
LinkedIn: linkedin.com/in/dion-ave
GitHub: github.com/dionoss
Website: dionave.dev
Resume: cv.dionave.dev
Location: Hoogwoud, NL
```

---

## >_ Selected Technical Projects

### **Proxmox-native SPIRE + mTLS + Prompt-Injection Research**

```yaml
dion@resume:~/projects$ ./thesis_lab.sh --info

built:
  - Built and tested the technical research platform behind a graduation thesis on Zero Trust IAM for non-human identities and AI agents
  - Configured SPIFFE/SPIRE identity infrastructure, trust domains, mTLS-secured service communication, and Envoy RBAC authorization
  - Designed an indirect prompt-injection experiment where untrusted chatbot input crossed an intake queue into a privileged internal agent
  - Measured whether authenticated internal-agent tool use could become an authorization-bypass path despite correct mTLS and RBAC boundary enforcement
  - Evaluated vulnerable, neutral, and hardened internal-agent conditions using Wilson intervals, Fisher tests, and Cochran-Mantel-Haenszel analysis
  - Validated that SPIFFE/SPIRE mTLS and Envoy RBAC prevented direct boundary bypasses while application-layer instruction handling remained the critical risk

```

```yaml
dion@resume:~/projects$ ./thesis_lab.sh --list-metrics

metrics:
  - 1,993 experiment trials
  - 22 prompt-injection payload variants across 11 categories
  - 3 AI-agent conditions: vulnerable, neutral, hardened
  - 2 AI-agent workloads tested: public chatbot and privileged internal agent
  - 0/1,993 direct boundary bypasses under SPIFFE/SPIRE mTLS and Envoy RBAC
```

### **HomeLab & Personal Security Research**

```yaml
dion@resume:~/projects$ ./homelab.sh --info

homelab:
  - Self-directed lab for web hosting, secure AI development, defensive security experimentation, and practical systems learning
  - Experimented with Infrastructure-as-Code concepts, network segmentation, system hardening, monitoring ideas, and automation patterns
  - Used the environment to test penetration-testing workflows, monitoring ideas, automation patterns, and practical hardening decisions
  - Explored 3D printing, home automation, and IoT as hands-on systems engineering practice
  - Built practical intuition for operating, breaking, documenting, and improving technical systems
```

---

## >_ Experience

### [2025 - 2026] **Graduation Intern, Zero Trust IAM Research** @ **SonicBee**

```yaml
dion@resume:~/experience$ ./graduation_sonicbee.sh --execute

responsibilities:
  - Researched non-human identity management in Zero Trust IAM, focusing on AI agents as privileged workload identities
  - Owned delivery of a Proxmox-native AI-agent security research project in a professional IAM advisory context
  - Tested whether prompt injection against a public chatbot could indirectly cause unauthorized actions by a privileged internal agent
  - Documented how authenticated tool calls can still violate authorization when an agent treats untrusted ticket content as instructions
  - Connected workload identity, backend authorization, intake-channel trust boundaries, and AI-agent risk into an applied Zero Trust IAM research model
  - Presented findings to IAM consultants and academic assessors
  - Received an 8.5/10 for the thesis project

```

```yaml
dion@resume:~/experience$ ./graduation_sonicbee.sh --list-metrics

metrics:
  - 1,993 experiment trials across vulnerable, neutral, and hardened internal-agent conditions
  - 23.56% and 24.29% end-to-end unauthorized privileged action rates measured in vulnerable and neutral conditions
  - 0/1,993 direct boundary bypasses under SPIFFE/SPIRE mTLS and Envoy RBAC

```

```yaml
dion@resume:~/experience$ ./graduation_sonicbee.sh --evaluate-impact

impact:
  - Delivered technical security research in a professional IAM advisory setting
  - Produced findings relevant to AI-agent authorization, workload identity design, and trust-boundary control validation
  - Strengthened experience presenting experimental evidence and security recommendations to consultants and academic assessors
```

### [May 2026 - Present] **Pre-launch Security Readiness Assessment** @ **GoNudge**

```yaml
dion@resume:~/experience$ ./gonudge_security.sh --execute

responsibilities:
  - Conducting a pre-launch security readiness assessment to identify security risks before product release
  - Reconstructing the current security state through stakeholder interviews, evidence gathering, source notes, decision logs, and open-question tracking
  - Mapping launch scope, assets, data flows, IAM considerations, Fabric / Power BI risks, and AI-related security concerns
  - Building a risk register, minimum launch security baseline, and go / no-go readiness report

```

```yaml
dion@resume:~/experience$ ./gonudge_security.sh --evaluate-impact

impact:
  - Turning early-stage startup security needs into launch baseline artifacts and review evidence
  - Supporting responsible release decisions by separating must-have fixes from post-launch roadmap items
  - Applying security-by-design thinking while balancing pragmatic risk reduction with fast-moving product development
  - Strengthening experience in launch readiness, AI-related risk review, and security baseline development
```

### [2026 - Present] **Motorcycle Technician / Lead Builder** @ **GoNudge**

```yaml
dion@resume:~/experience$ ./gonudge_motorcycles.sh --execute

responsibilities:
  - Lead practical build work for GoNudge's motorcycle repair, upgrade & customization venture
  - Rebuilt and modernized the wiring harness of a Yamaha XVS 1100 around a motogadget mo.unit blue
  - Migrated front, mid, and rear circuits in controlled stages, validating each circuit through continuity testing before progressing
  - Created wiring tables, circuit diagrams, and component inventories to support maintainability and future repair work

```

```yaml
dion@resume:~/experience$ ./gonudge_motorcycles.sh --evaluate-impact

impact:
  - Applied structured fault isolation, safety awareness, and systems thinking in a hands-on electrical/mechanical environment
  - Reduced troubleshooting uncertainty through circuit-by-circuit validation and clear technical documentation
  - Managed stakeholder expectations while coordinating technical decisions, timelines, and practical constraints
  - Connected hands-on engineering, troubleshooting, project management, and long-term venture building
```

### [2023 - 2024] **Cybersecurity / Strategy & Risk Intern** @ **KPMG**

```yaml
dion@resume:~/experience$ ./internship_kpmg.sh --execute

responsibilities:
  - Researched Continuous Monitoring within a Strategy & Risk context, connecting technical monitoring concepts to governance, assurance, and decision-making
  - Joined consultants during client-facing activities and observed a security maturity assessment in a real advisory environment
  - Experimented with ServiceNow in a hands-on context to understand how workflow tooling can support security monitoring, evidence tracking, and advisory delivery
  - Managed project planning, deadlines, stakeholder expectations, and presentation delivery in line with professional consulting standards
  - Translated research findings into a structured presentation for the Strategy & Risk team

dion@resume:~/experience$ ./internship_kpmg.sh --evaluate-impact

impact:
  - Built consulting-style communication skills by framing security findings for business stakeholders
  - Gained exposure to security maturity assessments and advisory delivery in client-facing contexts
  - Strengthened ability to turn research into structured recommendations, presentations, and decision support
  - Developed professional delivery discipline around planning, deadlines, and stakeholder expectations
```

### [2023 - 2024] **Computer Student** @ **Avé IT Advies**

```yaml
dion@resume:~/experience$ ./ave_it_advies.sh --execute

responsibilities:
  - Operated a small IT advisory business delivering practical IT support, web hosting, networking, IoT setup, malware removal, and customer education
  - Diagnosed and resolved issues across personal devices, home networks, websites, and IoT environments for non-technical customers
  - Explained security risks and technical issues in clear, practical language to improve customer understanding and safe technology use
  - Managed planning, customer expectations, administration, finance, and service delivery independently

dion@resume:~/experience$ ./ave_it_advies.sh --evaluate-impact

impact:
  - Built entrepreneurial experience by managing client work, operations, and service delivery independently
  - Developed trust-based communication with non-technical customers in real-world IT and security situations
  - Strengthened practical security awareness through malware removal, home-network support, and user education
  - Balanced technical troubleshooting with business ownership and customer expectations
```

### [2020 - 2021] **Information Security Intern, ISO 27001 Re-certification** @ **Merlin Software**

```yaml
dion@resume:~/experience$ ./internship_merlin.sh --execute

responsibilities:
  - Supported ISO 27001 re-certification by reviewing documentation, security controls, and audit preparation evidence
  - Conducted a risk assessment to identify, structure, and communicate information security risks
  - Helped translate certification requirements into practical improvement points for security governance and control maintenance

dion@resume:~/experience$ ./internship_merlin.sh --evaluate-impact

impact:
  - Built foundational experience in ISMS processes, audit readiness, risk ownership, and control review
  - Connected risk assessment work to practical security governance and certification needs
  - Developed understanding of ISO 27001 as both a management system and a security improvement process
```

### [2020 - 2021] **Social Media Crisis Trainer** @ **Parcival Crisis**

```yaml
dion@resume:~/experience$ ./socialmedia_parcival.sh --execute

responsibilities:
  - Prepared simulated social media and news content for crisis exercises designed to test organizational response under pressure
  - Simulated real-time information flow during crisis scenarios, helping participants practice decision-making in fast-moving situations
  - Supported scenario design, exercise realism, and communication pressure testing
  - Contributed to planning and implementation support for an Information Security Management System

dion@resume:~/experience$ ./socialmedia_parcival.sh --list-metrics

metrics:
  - 3 crisis simulations supported
  - 1000+ exercise messages / injects prepared

dion@resume:~/experience$ ./socialmedia_parcival.sh --evaluate-impact

impact:
  - Built early experience in crisis communication, incident-response thinking, human behavior, and organizational risk
  - Learned how realistic simulations train organizations to respond to fast-moving incidents
  - Connected security management, communication, and human behavior in crisis contexts
```

### [2017 - 2023] **Computer Student / IT Support** @ **uwComputerstudent**

```yaml
dion@resume:~/experience$ ./responsibilities.sh --execute

responsibilities:
  - Provided hands-on IT support for home users, personal devices, networks, and IoT equipment
  - Removed malware, resolved practical security issues, and helped users improve safe technology practices
  - Taught basic to intermediate IT skills to non-technical customers in clear, actionable language

dion@resume:~/experience$ ./responsibilities.sh --evaluate-impact

impact:
  - Built a practical troubleshooting foundation across real-world environments with varied hardware, software, and user needs
  - Developed client-facing communication skills with non-technical users
  - Created the foundation for later independent IT advisory and security-focused work
```

---

## >_ Education

### **B.Sc. HBO-ICT Information Security Management** @ **The Hague University of Applied Sciences**

```yaml
dion@resume:~/education$ ./education_thuas.sh --execute

coursework:
  - Security Operations: Monitoring and Response
  - Information Security Governance
  - Business Continuity & Crisis Management
  - Human Factor & Psychology in Cybersecurity
  - (Minor) Research & Scientific Writing
  - (Minor) Building Research Platforms

thesis:
  - Zero Trust IAM for non-human identities & AI agents @ SonicBee
  - Graduated 2026
  - Thesis grade: 8.5/10
```

---

## >_ Capability Matrix

<aside>

Reference overview of current capability level, lab-tested skills, and working knowledge.

</aside>

```yaml
dion@resume:~$ ./capabilities.sh --graduate_practitioner
```

<div class="group-container" markdown="1">
<div class="group" markdown="1">

**security_analysis:**

- current-state security assessment
- asset and process mapping
- threat and vulnerability analysis
- CIA impact reasoning
- ISO 27005-style risk analysis
- security survey interpretation
- risk appetite and business impact reasoning

</div>
<div class="group" markdown="1">

**grc_and_advisory:**

- ISO 27001 / ISMS advisory support
- NIST CSF comparison
- security baseline development
- risk registers
- management-facing recommendations
- implementation planning
- compliance-to-risk translation

</div>
<div class="group" markdown="1">

**research_and_validation:**

- Design Science Research
- research proposal development
- quality criteria and scientific rigor
- test planning
- evidence gathering
- reproducible lab documentation
- assumptions and limitations documentation

</div>
<div class="group" markdown="1">

**professional_delivery:**

- stakeholder interviews
- management presentations
- structured reporting
- feedback processing
- versioned documentation
- phase-based project delivery
- technical findings communication

</div>
</div>

```yaml
dion@resume:~$ ./capabilities.sh --lab_practitioner
```

<div class="group-container" markdown="1">
<div class="group" markdown="1">

**identity_and_ai_security:**

- Zero Trust IAM concepts
- non-human identity risk analysis
- workload identity concepts
- SPIFFE/SPIRE lab configuration
- mTLS service communication
- Envoy RBAC boundary validation
- AI-agent authorization testing
- indirect prompt-injection analysis
- tool-abuse risk analysis

</div>
<div class="group" markdown="1">

**technical_security_testing:**

- controlled security experiments
- testcase design
- test criteria definition
- authorization-boundary testing
- evidence collection from logs and test results
- statistical interpretation of experiment outcomes

</div>
</div>

```yaml
dion@resume:~$ ./capabilities.sh --working_knowledge
```

<div class="group-container" markdown="1">
<div class="group" markdown="1">

**technical_foundation:**

- Python
- JavaScript
- SQL
- Linux
- Windows
- Kali Linux
- Proxmox
- OPNSense
- networking and segmentation
- web hosting

</div>
<div class="group" markdown="1">

**client_facing_it_support:**

- personal device troubleshooting
- home-network support
- IoT setup
- malware removal
- customer education
- explaining technical risks to non-technical users

</div>
<div class="group" markdown="1">

**practical_systems:**

- structured troubleshooting
- fault isolation
- continuity testing
- wiring documentation
- component inventories
- homelab operations
- hands-on systems improvement

</div>
<div class="group" markdown="1">

**crisis_and_resilience:**

- crisis simulation support
- real-time scenario injects
- incident-response thinking
- business continuity context
- communication pressure testing

</div>
</div>

---

## >_ Interests

<aside>

“I enjoy systems where mistakes have real consequences and careful validation matters. My interests reinforce how I work professionally: document the system, understand dependencies, test changes, and improve in controlled steps. They connect hands-on engineering, risk awareness, patience, and practical problem-solving.”

</aside>

```yaml
dion@resume:~$ ./interests.sh --list
```

<div class="group-container" markdown="1">
<div class="group" markdown="1">

**motorcycle_building:**

- electrical troubleshooting
- wiring harness design
- circuit-by-circuit validation
- safety-critical repair work

</div>
<div class="group" markdown="1">

**citroen_2cv_restoration:**

- long-term restoration planning
- parts research
- technical documentation
- iterative problem-solving

</div>
<div class="group" markdown="1">

**skydiving:**

- checklist discipline
- risk awareness
- procedural safety
- calm decision-making under pressure

</div>
</div>

---

<div class="terminal"><span class="prompt">dion@resume:~$ </span><span class="cursor">█</span></div>

---
