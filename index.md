---
layout: cv
title: Dion Avé's CV
---

# >_ Dion Avé

<aside class="tagline">

Information Security Graduate | Zero Trust IAM & AI-Agent Security Research | Security Operations & GRC

</aside>

<section class="contact-panel" aria-label="Contact details">
  <div class="contact-command">dion@resume:~$ contact --compact</div>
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

Cybersecurity graduate focused on Zero Trust IAM, non-human identities, and AI-agent security. Built and evaluated a Proxmox-native SPIFFE/SPIRE research lab to test whether indirect prompt injection could make a privileged internal agent perform unauthorized backend actions. Combines hands-on security engineering with ISO 27001/GRC knowledge, technical risk assessment, and consulting-style communication.

<div class="evidence-strip" aria-label="Key evidence">
  <span><strong>1,993</strong> experiment trials</span>
  <span><strong>0</strong> direct boundary bypasses</span>
  <span><strong>8.5/10</strong> thesis grade</span>
</div>

---

## >_ Selected Technical Projects

### **Proxmox-native SPIRE + mTLS + Prompt-Injection Research**

```yaml
dion@resume:~/projects$ ./thesis_lab.sh --info

built:
  - Configured SPIFFE/SPIRE workload identities, trust domains, mTLS service communication, and Envoy RBAC
  - Designed an indirect prompt-injection experiment spanning a public chatbot, intake queue, and privileged internal agent
  - Tested vulnerable, neutral, and hardened agent conditions using 22 payload variants across 11 categories
  - Analysed outcomes using Wilson intervals, Fisher tests, and Cochran-Mantel-Haenszel analysis

result:
  - 23.56% and 24.29% unauthorized privileged-action rates in vulnerable and neutral conditions
  - 0/1,993 direct mTLS or RBAC boundary bypasses
  - Application-layer instruction handling remained the critical authorization risk
```

### **HomeLab & Personal Security Research**

```yaml
dion@resume:~/projects$ ./homelab.sh --info

homelab:
  - Operate a self-directed lab for secure AI development, web hosting, defensive experimentation, and systems learning
  - Test network segmentation, hardening, monitoring, automation, and penetration-testing workflows
  - Use Proxmox, OPNsense, Linux, IoT, and home-automation projects to build practical systems intuition
```

---

## >_ Experience

<section class="experience-entry" markdown="1">

### [2025–2026] **Graduation Intern, Zero Trust IAM Research** @ **SonicBee**

- Owned delivery of an AI-agent security research project in a professional IAM advisory environment.
- Connected workload identity, backend authorization, intake-channel trust, and prompt injection in an applied Zero Trust model.
- Documented how authenticated tool calls can still violate authorization when agents treat untrusted content as instructions.
- Presented experimental evidence and recommendations to IAM consultants and academic assessors; thesis graded **8.5/10**.

</section>

<section class="experience-entry" markdown="1">

### [May 2026–Present] **Pre-launch Security Readiness Assessment** @ **GoNudge**

- Conducting a pre-launch assessment covering assets, data flows, IAM, Fabric/Power BI, and AI-related risks.
- Reconstructing the current security state through interviews, evidence gathering, source notes, and decision logs.
- Building a risk register, minimum launch baseline, and go/no-go readiness report.
- Separating launch-critical fixes from pragmatic post-launch roadmap work.

</section>

<section class="experience-entry" markdown="1">

### [2026–Present] **Motorcycle Technician / Lead Builder** @ **GoNudge**

- Lead practical build work for a motorcycle repair, upgrade, and customization venture.
- Rebuilt a Yamaha XVS 1100 wiring harness around a motogadget mo.unit blue.
- Migrated circuits in controlled stages, validating each through continuity testing.
- Created wiring tables, circuit diagrams, and component inventories for maintainability.

</section>

<section class="experience-entry" markdown="1">

### [2023–2024] **Cybersecurity / Strategy & Risk Intern** @ **KPMG**

- Researched Continuous Monitoring in a Strategy & Risk context, connecting monitoring to governance and assurance.
- Observed client-facing work and a security maturity assessment in an advisory environment.
- Explored ServiceNow for security workflow, evidence tracking, and advisory delivery.
- Translated research into a structured presentation for business stakeholders.

</section>

<section class="experience-entry" markdown="1">

### [2023–2024] **Owner / IT Support Consultant** @ **Avé IT Advies**

- Operated a small IT advisory business covering support, web hosting, networking, IoT, and malware removal.
- Diagnosed devices, home networks, websites, and IoT environments for non-technical customers.
- Explained security risks in practical language while independently managing planning, administration, and delivery.

</section>

<section class="experience-entry compact-entry" markdown="1">

### [2020–2021] **Information Security Intern, ISO 27001 Re-certification** @ **Merlin Software**

- Supported ISO 27001 re-certification through control, documentation, and audit-evidence review.
- Conducted a risk assessment and translated certification requirements into practical improvements.

</section>

<section class="experience-entry compact-entry" markdown="1">

### [2020–2021] **Social Media Crisis Trainer** @ **Parcival Crisis**

- Prepared 1,000+ messages and injects across three crisis simulations.
- Simulated real-time information flows and supported ISMS planning and implementation.

</section>

<section class="experience-entry compact-entry" markdown="1">

### [2017–2023] **IT Support Consultant** @ **uwComputerstudent**

- Supported home users with devices, networks, IoT equipment, malware removal, and safer technology practices.
- Taught IT skills and explained technical issues in clear, actionable language.

</section>

---

## >_ Education

### **B.Sc. HBO-ICT Information Security Management** @ **The Hague University of Applied Sciences**

- Graduated **2026**; thesis completed at SonicBee with a grade of **8.5/10**.
- Focus areas: Security Operations, Information Security Governance, Business Continuity, Crisis Management, Human Factors, and research-platform development.

---

## >_ Core Capabilities

<div class="group-container capability-groups" markdown="1">
<div class="group" markdown="1">

**Identity & AI security**

- Zero Trust IAM and non-human identities
- SPIFFE/SPIRE workload identity
- mTLS and Envoy RBAC
- AI-agent authorization testing
- Indirect prompt-injection analysis

</div>
<div class="group" markdown="1">

**Security analysis & GRC**

- Current-state security assessment
- ISO 27001 / ISMS support
- Risk analysis and registers
- Security baseline development
- Management-facing recommendations

</div>
<div class="group" markdown="1">

**Research & validation**

- Controlled experiment design
- Authorization-boundary testing
- Evidence and log analysis
- Statistical interpretation
- Reproducible documentation

</div>
<div class="group" markdown="1">

**Technical foundation**

- Python, JavaScript, and SQL
- Linux, Windows, and Kali Linux
- Proxmox and OPNsense
- Networking and segmentation
- Web hosting and IoT

</div>
</div>

---

## >_ Interests

Motorcycle building and electrical troubleshooting · Citroën 2CV restoration · Skydiving

<div class="terminal"><span class="prompt">dion@resume:~$ </span><span class="cursor">█</span></div>

---
