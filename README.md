# Hi, I'm Sylvester Sergeant

**I build production-style infrastructure in a homelab — and document what breaks.**

Bayonne, NJ · lab status: running

Linux & Infrastructure Builder · Founder, Sylvect IT Services · Creator, SlyBuilds

I build in Proxmox, Linux, and Ansible, document it with real commands and real screenshots, and publish the full build logs on SlyBuilds. Through Sylvect IT Services, I bring that same infrastructure work to small businesses across NJ and NYC.

**Links:** [Portfolio](https://sylvesterserg.github.io/) · [SlyBuilds on Substack](https://slybuilds.substack.com) · [sylvect.biz](https://sylvect.biz) · [LinkedIn](https://www.linkedin.com/in/sylvester-sergeant/) · [Threads @sergeant_sly](https://www.threads.com/@sergeant_sly) · [Instagram @sylvect_it_solutions](https://www.instagram.com/sylvect_it_solutions)

---

## Start here

- **Building your own homelab?** Get the free guide: [Build Your First Production-Style Homelab](https://sylvesterserg.github.io/sly-command-center/guide/) — then follow the build logs on [SlyBuilds](https://slybuilds.substack.com/subscribe).
- **Hiring for Linux / infrastructure?** Skip to [02 Skills](#02-skills) — every skill links to a repo that proves it, and says where I've actually used it.
- **Run a small business that needs IT handled?** Skip to [05 Work with Sylvect](#05-work-with-sylvect) — or [book a call](https://sylvect.biz/book/).

---

## 01 About

|  |  |
| --- | --- |
| **My brand** | Founder, **SYLVECT TECH LLC** (dba Sylvect IT Services) — managed IT, infrastructure, and cybersecurity for small businesses in NJ / NYC metro. Creator of **SlyBuilds**, my personal build-in-public brand. |
| **Focus** | Linux infrastructure, Ansible automation, Proxmox virtualization, identity, networking, and the infrastructure AI workflows run on. |
| **Homelab** | Proxmox VE node, Ansible controller LXC, Rocky Linux VMs, Docker host, QNAP NAS, Tailscale remote access, n8n automation. UniFi gateway with VLAN segmentation is live (details below). |
| **Content** | SlyBuilds — follow-along build logs with real screenshots, real commands, and the failures included. |
| **Cares about** | Documentation that proves the work, idempotent automation, honest scope — no claims I haven't tested. |

### The lab

Where I test infrastructure, automation, and identity before it touches anyone else's environment.

- **Virtualization:** Proxmox VE (node `sly`) — QEMU VMs and LXC containers
- **Automation:** Ubuntu LXC Ansible controller, Ansible Core, GitHub Actions CI for playbook validation
- **Linux:** Rocky Linux managed nodes, Ubuntu / Debian guests, Docker host VM for self-hosted services and n8n workflows
- **Storage:** QNAP TS-231P3 NAS
- **Remote access:** Tailscale — no public port forwards for lab access
- **Networking:** UniFi Cloud Gateway Ultra at the edge with VLAN segmentation — the Trusted network is live on a U7 Lite access point; IoT and Guest segments are designed and staged. The lab segment still runs on a Netgear RAX80 by design, so lab addresses never move when the house network changes.
- **Dashboard:** [Homelab Command Center](https://github.com/sylvesterserg/homelab-command-center) — Python snapshot script pulling node health, guests, and storage from the Proxmox API into one dashboard, refreshed hourly

### Tech stack

- **Virtualization & compute:** Proxmox VE · Docker · QNAP NAS
- **Operating systems:** Rocky Linux / RHEL · Ubuntu · Debian
- **Automation & CI:** Ansible · n8n · GitHub Actions · Python
- **Networking:** UniFi (Cloud Gateway Ultra, U7 Lite) · VLAN segmentation · Tailscale · NGINX · firewalld
- **Identity & security:** Keycloak · OpenSCAP (CIS / STIG) · Cloudflare (Pages, Workers, Turnstile)
- **Business & content:** Zoho CRM · Git / GitHub · Substack
- **Enterprise IT support:** Salesforce Service Cloud · Ivanti Neurons MDM · Chef · Duo · YubiKey / FIDO2 & passkeys · Cisco Secure Client VPN · Google Workspace · Keeper · FileVault / BitLocker / PKI · macOS · Windows · ChromeOS · iOS · Android

---

## 02 Skills

No buzzword list — each skill links to the work, and the **Where** column says where I've actually used it:

- **Production** — used in paid professional work
- **Lab** — proven in my homelab, evidence linked
- **Learning** — in progress, not claimed as done

| Skill | Where | Proof |
| --- | --- | --- |
| Linux administration (Rocky / RHEL, Ubuntu, Debian) | Production + Lab | [Ansible Linux Infrastructure Lab](https://github.com/sylvesterserg/ansible-linux-infrastructure-lab) + [Linux Automation Toolkit](https://github.com/sylvesterserg/linux-automation-toolkit) |
| Ansible automation & idempotency | Lab | [Ansible Linux Infrastructure Lab](https://github.com/sylvesterserg/ansible-linux-infrastructure-lab) — verified deployment, firewall, HTTP, and zero-change rerun evidence |
| CI for infrastructure code | Lab | Same repo — GitHub Actions with ansible-lint + syntax check, documented green → red → green recovery test |
| Compliance automation (CIS / STIG) | Lab | [Linux Automation Toolkit](https://github.com/sylvesterserg/linux-automation-toolkit) — Ansible + OpenSCAP, HTML/XML audit reporting |
| Virtualization (Proxmox) | Lab | Ansible Lab (Proxmox VE host) + [Homelab Command Center](https://github.com/sylvesterserg/homelab-command-center) (Proxmox API tooling in Python) |
| Technical documentation | Production + Lab | Deployment SOPs, architecture docs, and troubleshooting notes in every project repo; build logs on [SlyBuilds](https://slybuilds.substack.com) |
| Workflow automation (n8n) | Production | [Sylvect Lead Intake](https://sylvect.biz) — live Worker + n8n + Zoho pipeline; Content Distributor + Social Publisher workflows for approval-gated publishing |
| Identity & access (Keycloak, joiner-mover-leaver) | Learning | In build — joiner flow tested; mover/leaver not yet tested, not claimed as complete |

**Open to:** remote Linux / infrastructure / systems roles where documented, automated work matters. Based in the NJ / NYC metro.
**Reach me:** [LinkedIn](https://www.linkedin.com/in/sylvester-sergeant/) — or through [sylvect.biz](https://sylvect.biz).

This profile covers my own builds and my own company only — SlyBuilds and Sylvect. That's deliberate: what you see here is work I designed, built, and can walk you through line by line.

---

## 03 Projects

### Featured: Ansible Linux Infrastructure Lab

**[ansible-linux-infrastructure-lab](https://github.com/sylvesterserg/ansible-linux-infrastructure-lab)** — a working, repeatable Linux web-server deployment on Proxmox, validated end to end.

- Ubuntu LXC Ansible controller managing a Rocky Linux VM over SSH key auth
- Playbook installs/enables Nginx, deploys a custom landing page, configures firewalld, authorizes HTTP, and asserts the page is served
- GitHub Actions CI on the repo: ansible-lint + syntax check, with a documented green → red → green failure-recovery test

Verified results from the live build:

| Test | Outcome |
| --- | --- |
| SSH + Ansible ping | `pong` from Rocky node |
| Initial Nginx deployment | `ok=6 changed=3 failed=0` |
| Firewall rollout | `ok=8 changed=1 failed=0` |
| HTTP test | `200 OK`, expected page served |
| Idempotency rerun | `ok=8 changed=0 failed=0` |

Read the build log: [I Automated a Linux Web Server with Ansible](https://slybuilds.substack.com/p/i-automated-a-linux-web-server-with)

Scope, honestly: one managed node, private lab network, HTTP only. No fleet, AWS, Kubernetes, or HA claims — that's the point of documenting it this way.

### Infrastructure & automation

| Project | What it does |
| --- | --- |
| **[Ansible Linux Infrastructure Lab](https://github.com/sylvesterserg/ansible-linux-infrastructure-lab)** | Ansible + Proxmox + Rocky Linux deployment with SOPs, architecture docs, troubleshooting notes, and screenshot evidence. CI-validated. |
| **[Linux Automation Toolkit](https://github.com/sylvesterserg/linux-automation-toolkit)** | Ansible + OpenSCAP automation for audit-ready compliance reporting on Red Hat systems — CIS/STIG scans with HTML and XML report generation. |
| **[Homelab Command Center](https://github.com/sylvesterserg/homelab-command-center)** | One dark dashboard for an entire Proxmox homelab: node health, every guest, service launchers, storage. Python snapshot script + full build log. |
| **[Sylvect Lead Intake](https://sylvect.biz)** | The pipeline behind sylvect.biz's contact forms: Cloudflare Worker → n8n validation, redaction, and dedupe → Zoho CRM lead + next-business-day triage task + phone ping, with a paired error-relay workflow. Live in production. |
| **Content Distributor + Social Publisher (n8n)** | Approval-gated publishing pipeline: one Substack article becomes Threads, Instagram, LinkedIn, and short-form variants; the Publisher posts only per-channel approvals, with platform tokens in n8n's encrypted credential store. |

### Portfolio & brand

| Project | What it does |
| --- | --- |
| **[SLY Command Center](https://github.com/sylvesterserg/sly-command-center)** | My public portfolio hub: free homelab build guide, lab project walkthroughs, toolkit, and services funnel. |
| **[Sylvect Brand Kit](https://github.com/sylvesterserg/sylvect-brand-kit)** | The official brand system for Sylvect IT Services: 15 SVG logo masters, color palette, typography, templates, usage guidelines. |

### In progress

| Project | Status |
| --- | --- |
| **Keycloak IAM lab** | Identity / joiner-mover-leaver workflows in the homelab. In build — mover/leaver flows not yet tested, not claimed as complete. |

Study forks on my profile (Fleet, osquery, OpenSCAP, NetworkChuck guides) are research references for the work above — labeled as forks in their descriptions, not presented as my own projects.

---

## 04 What broke

The failures get documented too. That's where the actual learning is.

- **CI went red — on purpose.** I broke the Ansible playbook deliberately to prove the pipeline catches it, then fixed it: green → red → green, documented in the [Ansible lab](https://github.com/sylvesterserg/ansible-linux-infrastructure-lab) and its [build log](https://slybuilds.substack.com/p/i-automated-a-linux-web-server-with).
- **The VM that moved.** After a memory upgrade and reboot, my Docker host's DHCP address drifted to a new IP. Every health check passed — my monitoring talks to Proxmox, not the guest IP — while my own SSH pointed at a stranger device at the old address. Lesson, now a rule: after any VM power change, verify the guest's LAN address through the hypervisor before calling the work done, and say the address out loud in the report.
- **The access point that died mid-upgrade.** The U6 Lite slated for my UniFi cutover died before the new network was finished. Replaced it with a U7 Lite, re-adopted, and had the production SSID live the same day — the upgrade shipped, just not with the hardware it started with.
- **Still open: Keycloak mover/leaver.** The joiner flow works. Mover and leaver flows are built but untested, so they're listed as untested — here and everywhere else I describe this lab.

---

## 05 Work with Sylvect

Sylvect IT Services is my company — managed IT, infrastructure, and cybersecurity for small businesses in NJ / NYC metro that have outgrown break-fix but don't need a full-time IT hire.

- Infrastructure and network projects, built and documented the same way as the labs above
- IT oversight and vendor accountability for teams of 10–75
- Microsoft 365 and endpoint management

**Next step:** [Book a call at sylvect.biz/book](https://sylvect.biz/book/) — or start with the free [homelab guide](https://sylvesterserg.github.io/sly-command-center/guide/) and the [SlyBuilds build logs](https://slybuilds.substack.com) to see how I work before you ever talk to me.

---

## 06 Contact

- **SlyBuilds (Substack)** — [slybuilds.substack.com](https://slybuilds.substack.com) — homelab and infrastructure build logs: one build, one test, what broke
  - [I Automated a Linux Web Server with Ansible](https://slybuilds.substack.com/p/i-automated-a-linux-web-server-with)
  - [I Built a Command Center for My Entire Homelab](https://slybuilds.substack.com/p/i-built-a-command-center-for-my-entire)
- **Threads** — [@sergeant_sly](https://www.threads.com/@sergeant_sly)
- **Business** — [sylvect.biz](https://sylvect.biz) · Sylvect IT Services for NJ/NYC small businesses
- **Jobs** — [LinkedIn](https://www.linkedin.com/in/sylvester-sergeant/)

---

I document everything I build. Code, write-ups, and mistakes included.
