# Great-Fox Security Audit

**Project ID:** MST-018  
**Status:** 🔵 in_progress  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

Weekly security review of all Fox infrastructure (great-fox, fox-ollama). Check for unauthorized access, update packages, review logs, verify firewall rules, rotate credentials as needed.
STALE in_progress tasks (>7d since last activity): T-181, T-182, T-183, T-184

---

## Tasks (5 total)


### ✅ DONE (5)

#### T-180: Automated weekly security scan script

Script: tools/security/weekly_security_scan.sh (outputs to knowledge/infrastructure/security-audits/)

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 60min

---

#### T-181: Review UFW/firewall rules

UFW firewall reviewed - properly configured, SSH Tailscale-only

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 15min
- **Completed:** 2026-02-08

---

#### T-182: Check for failed SSH attempts

SSH failed attempts analyzed - 48,934 total failures, top IPs documented

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 10min
- **Completed:** 2026-02-08

---

#### T-183: Update system packages

System packages updated - no upgrades needed, all current

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 15min
- **Completed:** 2026-02-08

---

#### T-184: Verify backup integrity

Backup integrity verified - all DigitalOcean backups healthy, local tarballs valid

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 10min
- **Completed:** 2026-02-08

---

