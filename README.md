## Hi, I'm Dan 👋

Senior IT Engineer with seven years in MSP support, data centre operations and school IT.
For the last three years I've been the lead engineer on site at a UK secondary school,
looking after about 700 managed devices on a Microsoft estate. Before that I worked in a data
centre and at a managed service provider.

I mostly work with **Entra ID, Intune, Microsoft 365, Azure, Windows Server, Active Directory
and Hyper-V**. I like turning one-off fixes into scripts and repeatable processes, and writing
things down so the next person doesn't have to start again.

### What I work on

- **Identity**: Entra ID, Conditional Access, staff MFA, planning the move off on-premises AD
- **Devices**: Intune for Windows, iPad and Mac, Apple Platform SSO, remediation scripts
- **Azure**: tenant baseline, Azure Policy, budget alerts, Azure Arc for on-premises servers, GitHub OIDC
- **Infrastructure**: Windows Server, Hyper-V and Hyper-V Replica, switching, Wi-Fi, firewalls, WAN failover
- **Automation**: PowerShell, Python, GitHub Actions
- **AI**: building internal tools with Claude Code; a team of AI agents that fixes logged bugs overnight under
  human approval; designing a permission-aware study assistant over SharePoint
- **Operations**: one desktop tool for remote support to servers and PCs, UPS and power
  monitoring, patch compliance checks that don't just trust the RMM's "fully patched"

### Results

- **Cutting over £11,000 a year**: just under £8,000 already saved by replacing paid tools with
  in-house web apps (ten now in production), and about £3,700 more once the move from Jamf to Intune finishes (pupil
  iPads and new Macs done)
- **Apps that look after themselves**: more than 1,000 changes merged through one security
  pipeline; AI agents fix routine bugs overnight, I approve each change, and approved changes
  deploy themselves through staging with automatic rollback
- **Replaced emailed spreadsheets of pupil data** with a secure attendance app, built and live in
  about a week, with a full audit log and its data protection impact assessment drafted alongside the build
- **Built a hands-on technical assessment** for hiring engineers: an isolated virtual lab that
  candidates reach in a browser, marked automatically by script
- **Raised the IT standard**: rewrote about 20 IT policies into 10; the school is on track for
  Cyber Essentials in 2027
- **Replaced an unreliable phone system** with hosted 3CX (about 65 handsets)
- **Refreshed the Wi-Fi** with 51 access points, and complaints dropped sharply
- **Promoted to Senior IT Engineer** within 21 months

### Projects

| Repo | What it shows |
| --- | --- |
| [m365-tenant-assessment](https://github.com/williams1787/m365-tenant-assessment) | Read-only security assessment of a Microsoft 365 tenant in minutes: 18 checks across MFA, admin roles, guests, apps, sharing and devices, with a report of what to fix |
| [entra-ca-baseline](https://github.com/williams1787/entra-ca-baseline) | Conditional Access policies as code: MFA for everyone, legacy auth blocked, phishing-resistant MFA for admins, with drift checks and a safe report-only deploy |
| [intune-baseline](https://github.com/williams1787/intune-baseline) | Intune compliance policies and Windows update rings as code, with drift checks, a safe unassigned deploy and tests that hold update rings to the 14-day patching rule |
| [azure-landing-zone-bicep](https://github.com/williams1787/azure-landing-zone-bicep) | Azure landing zone in Bicep: policy guardrails, central logging, a budget, a locked-down hub network and Key Vault, tested in CI and deployed with OIDC |
| [ad-dependency-audit](https://github.com/williams1787/ad-dependency-audit) | Finding everything that still depends on Active Directory before a move to Entra ID |
| [intune-scripts](https://github.com/williams1787/intune-scripts) | Intune detection and remediation scripts for common classroom and office fixes |
| [azure-arc-pilot](https://github.com/williams1787/azure-arc-pilot) | Readiness checks, landing zone and estate report for bringing on-premises servers into Azure Arc |
| [network-diagram-as-code](https://github.com/williams1787/network-diagram-as-code) | A network diagram generated from a YAML file, so it stays up to date |
| [secure-app-pipeline](https://github.com/williams1787/secure-app-pipeline) | A CI/CD pipeline with security gates: secret and vulnerability scanning, staging, controlled release |
| [entra-sso-react-starter](https://github.com/williams1787/entra-sso-react-starter) | A starter web app with Entra ID single sign-on, containerised and running through that pipeline |
| [case-studies](https://github.com/williams1787/case-studies) | Short write-ups: Jamf to Intune, a Hyper-V Replica outage, a phone system rollout, secure app delivery, self-maintaining apps, a technical assessment lab |

### How I build software

I'm an infrastructure engineer, not a software developer. I build the web apps with
[Claude Code](https://claude.com/claude-code) as an AI pair programmer. I set the requirements,
the architecture and the security rules, review every change, and run the hosting, CI/CD and
monitoring myself. The pipeline repo shows the guardrails that make that safe. AI agents now do
much of the routine maintenance too, but nothing reaches production without my approval.

### Currently

- Studying for **MD-102** (Endpoint Administrator), then **AZ-104** (Azure Administrator)

📫 [LinkedIn](https://www.linkedin.com/in/dan-williams-24baba224)
