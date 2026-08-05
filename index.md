---
layout: cv
title: Dion Avé's CV
---

# >_ Dion Avé

<aside class="tagline">

<strong>HBO-ICT Graduate · Information Security Management</strong><br>
Governance, Risk & Compliance Track · Zero Trust IAM · AI-Agent Security Research

</aside>

<section class="contact-panel" aria-label="Contact details">
  <div class="contact-grid">
    <div><span>Email</span>{% if site.contact.email_href %}<a href="mailto:{{ site.contact.email_href }}">{{ site.contact.email }}</a>{% else %}<strong>{{ site.contact.email }}</strong>{% endif %}</div>
    <div><span>Phone</span>{% if site.contact.phone_href %}<a href="tel:{{ site.contact.phone_href }}">{{ site.contact.phone }}</a>{% else %}<strong>{{ site.contact.phone }}</strong>{% endif %}</div>
    <div><span>Location</span><strong>Hoogwoud, NL</strong></div>
    <div><span>LinkedIn</span><a href="https://linkedin.com/in/dion-ave">linkedin.com/in/dion-ave</a></div>
    <div><span>GitHub</span><a href="https://github.com/dionoss">github.com/dionoss</a></div>
    <div><span>Web</span><a href="https://dionave.dev">dionave.dev</a></div>
  </div>
</section>

---

## >_ Professional Summary

HBO-ICT graduate specializing in **Information Security Management** through the **Governance, Risk and Compliance** track, combining security governance and risk analysis with hands-on **Zero Trust IAM** and **AI-agent authorization** research.

Built and evaluated a Proxmox-native SPIFFE/SPIRE research lab and translated experimental evidence into practical control-design conclusions.

<div class="evidence-strip" aria-label="Key evidence">
  <span><strong>1,993</strong> experiment trials</span>
  <span><strong>24.29%</strong> neutral-agent UPAE*</span>
  <span><strong>0/664</strong> hardened-agent UPAE*</span>
</div>
<p class="metric-note">* <abbr title="Unauthorized Privileged Action Execution">UPAE</abbr> = Unauthorized Privileged Action Execution.</p>

---

## >_ Selected Technical Projects

<section class="project-card featured-project" markdown="1">

### **Proxmox-native SPIRE + mTLS + Prompt-Injection Research**
<div class="project-stack">SPIFFE/SPIRE · Envoy · mTLS · Proxmox · Statistical testing</div>

```yaml
dion@resume:~/projects$ ./thesis_lab.sh --info

built:
  - Configured SPIFFE/SPIRE workload identities, trust domains, mTLS service communication, and Envoy RBAC
  - Designed an indirect prompt-injection experiment spanning a public chatbot, intake queue, and privileged internal agent
  - Tested vulnerable, neutral, and hardened agent conditions using 22 payload variants across 11 categories
  - Analysed outcomes using Wilson intervals, Fisher tests, and Cochran-Mantel-Haenszel analysis

result:
  - C0/C1 UPAE: 23.56%/24.29%; statistically indistinguishable (Fisher p = 0.797)
  - C2: 0/664 observed UPAE, while data exfiltration remained possible in 24.59% of trials
  - 0/1,993 direct mTLS or RBAC boundary bypasses

conclusion:
  - Identity and RBAC controlled access correctly; the agent's decision, not its identity, was compromised
```

</section>

<section class="project-card" markdown="1">

### **Control Station — Governed Homelab & AI-Agent Operations**
<div class="project-stack">Docker · Gitea · OpenBao · Python · SQLite · SOPS/age · systemd</div>

```yaml
dion@resume:~/projects$ ./control_station.sh --info

platform:
  - Built a Git-backed source of truth for deployed services, operational state, architecture decisions, and change evidence
  - Operate self-hosted Gitea, OpenBao, service monitoring, backups, and a Python/SQLite agent capability registry

security:
  - Separated non-root agent identities, sandboxed runtimes, fixed worktrees, protected PRs, and human-gated elevation
  - Added SOPS/age secret handling, task-scoped credentials, audit telemetry, and drift detection

governance:
  - Use schema-validated architecture records, change classifications, review evidence, and recovery procedures
  - Document unresolved risks explicitly rather than presenting the environment as fully hardened
```

</section>

---

## >_ Experience

<div class="career-timeline">
<section class="career-entry featured" markdown="1">
<div class="career-date">2025–2026</div>
<div class="career-content" markdown="1">

### **Graduation Intern, Zero Trust IAM Research**
<div class="career-company">SonicBee</div>

- Owned delivery of an AI-agent security research project in a professional IAM advisory environment.
- Connected workload identity, backend authorization, intake-channel trust, and prompt injection in an applied Zero Trust model.
- Documented how authenticated tool calls can still violate authorization when agents treat untrusted content as instructions.

<div class="career-impact">1,993 trials · Thesis grade 8.5/10</div>

</div>
</section>

<section class="career-entry featured" markdown="1">
<div class="career-date">May 2026–Present</div>
<div class="career-content" markdown="1">

### **Pre-launch Security Readiness Assessment**
<div class="career-company">GoNudge</div>

- Conducting a pre-launch assessment covering assets, data flows, IAM, Fabric/Power BI, and AI-related risks.
- Reconstructing the current security state through interviews, evidence gathering, source notes, and decision logs.
- Building a risk register, minimum launch baseline, and go/no-go readiness report.

<div class="career-impact">Launch baseline · Risk register · Go/no-go evidence</div>

</div>
</section>

<h2 class="print-continuation">&gt;_ Experience — continued</h2>

<section class="career-entry" markdown="1">
<div class="career-date">2023–2024</div>
<div class="career-content" markdown="1">

### **Cybersecurity / Strategy & Risk Intern**
<div class="career-company">KPMG</div>

- Researched Continuous Monitoring in a Strategy & Risk context, connecting monitoring to governance and assurance.
- Observed client-facing work and a security maturity assessment in an advisory environment.
- Explored ServiceNow and translated research into a structured presentation for business stakeholders.

</div>
</section>

<section class="career-entry" markdown="1">
<div class="career-date">2023–2024</div>
<div class="career-content" markdown="1">

### **Owner / IT Support Consultant**
<div class="career-company">Avé IT Advies</div>

- Operated a small IT advisory business covering support, web hosting, networking, IoT, and malware removal.
- Diagnosed devices, home networks, websites, and IoT environments for non-technical customers.
- Explained security risks while independently managing planning, administration, and delivery.

</div>
</section>

<section class="career-entry supporting" markdown="1">
<div class="career-date">2026–Present</div>
<div class="career-content" markdown="1">

### **Motorcycle Technician / Lead Builder**
<div class="career-company">GoNudge</div>

- Rebuilt a Yamaha XVS 1100 wiring harness around a motogadget mo.unit blue.
- Validated circuits in controlled stages and documented the system for maintainability.

</div>
</section>
</div>

### Earlier Experience

<div class="earlier-experience">
<section markdown="1">

**Information Security Intern** · Merlin Software · 2020–2021

- Supported ISO 27001 re-certification and conducted a practical risk assessment.
</section>
<section markdown="1">

**Social Media Crisis Trainer** · Parcival Crisis · 2020–2021

- Prepared 1,000+ injects across three crisis simulations and supported ISMS work.
</section>
<section markdown="1">

**IT Support Consultant** · uwComputerstudent · 2017–2023

- Supported and educated home users across devices, networks, IoT, and malware removal.
</section>
</div>

---

## >_ Education

<section class="education-card" markdown="1">
<div class="education-year">Graduated 2026</div>

### **B.Sc. HBO-ICT — Information Security Management**
<div class="education-school">The Hague University of Applied Sciences</div>

**Track:** Governance, Risk and Compliance<br>
**Thesis:** Zero Trust IAM for non-human identities and AI agents @ SonicBee<br>
**Result:** 8.5/10

Security Operations · Information Security Governance · Business Continuity · Human Factors

</section>

---

## >_ Core Capabilities

<div class="group-container capability-groups" markdown="1">
<div class="group featured-capability" markdown="1">

**Governance, risk & compliance**

- GRC specialization track
- ISO 27001 / ISMS support
- Risk analysis and registers
- Security baseline development

</div>
<div class="group" markdown="1">

**Identity & AI security**

- Zero Trust IAM and non-human identities
- SPIFFE/SPIRE workload identity
- mTLS and Envoy RBAC
- AI-agent authorization testing

</div>
<div class="group" markdown="1">

**Technical foundation**

- Python, JavaScript, and SQL
- Linux, Windows, and Kali Linux
- Proxmox and OPNsense
- Networking and segmentation

</div>
<div class="group" markdown="1">

**Research & validation**

- Controlled experiment design
- Authorization-boundary testing
- Evidence and log analysis
- Statistical interpretation

</div>
</div>

---

## >_ Interests

<div class="interest-grid">
  <div><strong>Motorcycle building</strong><span>Electrical troubleshooting · Controlled validation</span></div>
  <div><strong>Citroën 2CV restoration</strong><span>Long-term planning · Technical documentation</span></div>
  <div><strong>Skydiving</strong><span>Checklist discipline · Risk awareness</span></div>
</div>

<div class="terminal"><span class="prompt">dion@resume:~$ </span><span class="cursor">█</span></div>

---
