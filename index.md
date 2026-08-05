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
