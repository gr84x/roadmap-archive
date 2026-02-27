# Credential Manager (CC)

**Project ID:** MST-025  
**Status:** 📦 archived  
**Category:** N/A  
**Owner:** Fox  
**Repository:** N/A

CC feature to centrally manage API tokens, client IDs, and secrets. Track expiration dates. Discord notification when tokens expire or need rotation. Replaces manual .credentials.gpg management.

---

## Tasks (6 total)


### ✅ DONE (6)

#### T-280: Design credential storage model (encrypted at rest)

Comprehensive design at knowledge/projects/credential-manager/DESIGN.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-281: Build CC credential list/detail views

Show name, type, expiry, last used, masked value

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 480min

---

#### T-282: Build add/edit/delete credential flows

POST/PUT/DELETE endpoints + form template + delete confirmation. Deployed to great-fox.

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-283: Token expiration tracking + Discord alerts

Script at tools/credentials/check-expiry.py, docs in knowledge/projects/credential-manager/expiry-alerts.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

#### T-284: Migrate existing credentials from .credentials.gpg

Migration tool built at tools/credentials/migrate_from_credentials_gpg.py; 7 credentials imported; docs at knowledge/projects/credential-manager/migration.md

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 120min

---

#### T-285: Auto-refresh support for OAuth tokens

Script at tools/credentials/refresh_oauth.py, docs in knowledge/projects/credential-manager/oauth-refresh.md — Google + Spotify support

- **Priority:** 50
- **Owner:** Fox
- **Category:** N/A
- **Estimated:** 240min

---

