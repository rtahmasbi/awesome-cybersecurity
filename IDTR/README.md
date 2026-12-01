
# eval harness for IDTR data layer
- Benign baseline corpus: realistic identity telemetry (AD/Entra ID/Okta logs, Kerberos events, auth logs, directory changes, privilege assignments, MFA events). Include diverse org shapes: service accounts, admins, contractors, and seasonal and travel patterns, since false positives come from here.
- Attack scenario library: parameterized, versioned scenarios mapped to MITRE ATT&CK (credential stuffing, password spray, Kerberoasting, DCSync, Golden/Silver Ticket, pass-the-hash/ticket, MFA fatigue, token theft, impossible travel, privilege escalation, AD object tampering, shadow admins).
- Injection/composition engine: overlays attack events onto benign timelines, with control over timing, dwell time, noise level, and evasion (low-and-slow, living-off-the-land).
- Synthetic generator and/or red-team replay: synthetic for scale, replayed real attack captures (e.g., from a lab AD environment with Atomic Red Team or similar) for realism.





# ITDR Eval Harness: ATT&CK Mapping and Attack Paths
  
## 1. Scenario to ATT&CK mapping
 
| Scenario | Primary | Related | Tactic | Key telemetry |
|---|---|---|---|---|
| Credential stuffing | T1110.004 | T1078 | Credential Access | IdP sign-in logs (Entra, Okta) |
| Password spray | T1110.003 | T1078, T1201 (policy discovery) | Credential Access | 4625, 4771, 4776, IdP sign-in logs |
| Kerberoasting | T1558.003 | T1558.004 (AS-REP roasting) | Credential Access | DC 4769 (RC4, burst of SPNs) |
| DCSync | T1003.006 | T1098 (replication rights grant) | Credential Access | DC 4662 (replication GUIDs), network DRSUAPI |
| Golden Ticket | T1558.001 | T1550.003 | Credential Access | DC 4769 without 4768, anomalous ticket lifetime |
| Silver Ticket | T1558.002 | T1550.003 | Credential Access | Target-host 4624 with no DC 4769 |
| Pass-the-hash | T1550.002 | T1021.002 (SMB), T1021.006 (WinRM) | Lateral Movement | 4624 type 3 NTLM fan-out |
| Pass-the-ticket | T1550.003 | T1558 | Lateral Movement | Same ticket from two hosts, 4768/4769 |
| MFA fatigue | T1621 | T1556.006, T1098.005 (device registration), T1111 | Credential Access | Okta push events, Entra MFA logs, factor enrollment |
| Token theft: session cookie | T1539, T1550.004 | T1557 (AiTM), T1606.001 | Credential Access, Lateral Movement | Session ID reuse across IP/ASN/UA |
| Token theft: app/OAuth token | T1528 | T1550.001, T1671 | Credential Access, Lateral Movement | Consent grants, non-interactive sign-ins |
| Token theft: forged SAML | T1606.002 | T1484.002, T1556.007 | Credential Access | Federation audit logs, SAML assertions with no IdP login |
| Impossible travel | T1078.004 (analytic, not a technique) | T1078 | Initial Access, Defense Evasion | Geo-tagged sign-ins |
| Privilege escalation | T1098.007, T1098.003 | T1548, T1484, T1078 | Privilege Escalation | 4728/4732/4756, Entra role audit logs |
| AD object tampering | T1098 | T1484.001, T1484.002, T1136.002, T1134.005, T1556.001, T1207 | Persistence, Defense Evasion | 5136/5137, ACL changes |
| Shadow admins | T1078.002 (abuse; the condition itself is not a technique) | T1087.002, T1069.002, T1098 | Discovery, Privilege Escalation | LDAP ACL enumeration, effective-privilege graph |
 
**Modeling notes**
 
- Impossible travel, privilege escalation (a tactic) and shadow admins (a condition) don't map one-to-one to techniques. Model them as `detection_analytic`, `technique` and `condition` types in the scenario schema.
- Token theft is three scenarios with different telemetry and different detections. Keep them separate or misses get hidden.
- Pass-the-hash (NTLM) and pass-the-ticket (Kerberos) share a parent (T1550) but produce different telemetry.
## 2. Additional techniques to cover
 
### Credential access
- T1110.001, T1110.002: password guessing and offline cracking
- T1003.001 (LSASS), T1003.002 (SAM), T1003.003 (NTDS.dit), T1003.004 (LSA secrets), T1003.005 (cached domain credentials)
- T1557.001: LLMNR/NBT-NS poisoning and SMB relay (NTLM relay)
- T1187: forced authentication
- T1649: steal or forge authentication certificates (AD CS abuse, ESC1 to ESC8)
- T1552.001, T1552.005, T1555.006: credentials in files, cloud metadata API, cloud secrets managers
- T1556.001, T1556.007, T1556.009: DC authentication patching (Skeleton Key), hybrid identity tampering (PTA agent, Entra Connect), conditional access policy modification
### Persistence and privilege escalation in cloud identity
- T1098.001: additional cloud credentials (new secrets on service principals and app registrations)
- T1098.002: additional email delegate permissions
- T1098.005: device registration
- T1136.003: create cloud account
- T1484.002: tenant trust modification (adding a federated domain)
- T1671: cloud application integration (malicious OAuth apps)
- T1078.001, T1078.003: default and local accounts
### Discovery
- T1087.004, T1069.003: cloud account and cloud group discovery
- T1482: domain trust discovery
- T1201: password policy discovery
- T1018, T1135: remote system and network share discovery
### Lateral movement
- T1021.001 (RDP), T1021.002 (SMB/admin shares), T1021.003 (DCOM), T1021.006 (WinRM)
- T1550.004: web session cookie
### Defense evasion and impact
- T1562.008: disable or modify cloud logs
- T1070: indicator removal (event log clearing)
- T1531: account access removal
- T1114.003: email forwarding rule
### Collection and exfiltration after identity compromise
- T1213, T1530, T1537
### Suggested priority
Add these first, since they are common in real incidents and often detector blind spots: T1649 (AD CS), T1557.001 (relay), T1003.001/.003 (LSASS, NTDS), T1098.001 and T1671 (cloud app and credential persistence), T1556.007/.009 (hybrid identity and conditional access tampering).
 
## 3. Attack paths
 
Each path is a chain you can encode as a `chain` in the scenario JSON. "Detection points" are where a good detector should fire. "Critical link" marks the step that must be caught for the chain to count as detected before impact.
 
### Path 1: Classic on-prem AD takeover
**Spray to domain dominance**
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Password spray against domain accounts | T1110.003 | 4625, 4771, 4776 | Many users, few attempts each, one source |
| 2 | Kerberoast service accounts | T1558.003 | 4769 (RC4, SPN burst) | Burst of TGS requests from non-service account |
| 3 | Add compromised account to privileged group | T1098.007 | 4728, 4732, 4756 | Group change outside change process (**critical link**) |
| 4 | DCSync to dump all hashes | T1003.006 | 4662, DRSUAPI | Replication request from non-DC (**critical link**) |
| 5 | Forge Golden Ticket for persistence | T1558.001 | 4769 without 4768 | Anomalous ticket lifetime or missing TGT |
 
Evasion variants: spray spread across days, AES-encrypted ticket requests, rights granted through nested groups.
 
### Path 2: Relay to credential dump
**LLMNR poisoning to domain admin**
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Poison LLMNR/NBT-NS or coerce authentication | T1557.001, T1187 | Network sensor, 4624 type 3 | Unexpected NTLM auth to non-server host |
| 2 | Relay NTLM to an admin-accessible host | T1557.001, T1021.002 | 4624, SMB signing logs | Same credential used from a host that did not initiate it |
| 3 | Dump LSASS or SAM on the relayed host | T1003.001, T1003.002 | EDR, Sysmon 10 | Handle to lsass.exe from unusual process |
| 4 | Pass-the-hash to move laterally | T1550.002 | 4624 type 3 NTLM fan-out | Admin account NTLM from workstation |
| 5 | Dump NTDS.dit or DCSync | T1003.003, T1003.006 | 4662, VSS events | Replication or shadow copy on DC |
 
### Path 3: AD CS abuse
**Low-privilege user to domain admin via certificate template**
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Enumerate certificate templates and CAs | T1087.002, T1649 | LDAP queries, CA logs | Enumeration of enrollment services by non-admin |
| 2 | Request certificate with attacker-supplied SAN (vulnerable template, e.g. ESC1) | T1649 | CA 4886/4887, template audit | Certificate issued with SAN not matching requester (**critical link**) |
| 3 | Authenticate via PKINIT as the target admin | T1550.003, T1649 | DC 4768 with certificate | Admin TGT requested via certificate from unusual host |
| 4 | Persist with long-lived certificate | T1649 | CA logs | Certificate with long validity for privileged identity |
 
Often invisible to detectors without CA logs. Make CA audit logging a required log source for this scenario.
 
### Path 4: AiTM to M365 data theft
**Session token theft in the cloud**
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Phish through an adversary-in-the-middle proxy | T1557, T1539 | Email gateway, sign-in logs | Sign-in from proxy IP/ASN, atypical user agent |
| 2 | Replay stolen session cookie | T1550.004 | SigninLogs, NonInteractive logs | Same session ID from new IP/ASN, no MFA preceding (**critical link**) |
| 3 | Create inbox rule or forwarding | T1114.003 | Exchange audit logs | New hidden rule or external forward after anomalous session |
| 4 | Register device or MFA method | T1098.005, T1556.006 | AuditLogs | New factor within minutes of anomalous sign-in |
| 5 | Grant consent to malicious OAuth app | T1671, T1528 | AuditLogs (consent grant) | Consent to unverified app with broad scopes |
| 6 | Bulk access to mail and files | T1213, T1530 | Unified audit log | Volume spike on a recently compromised identity |
 
### Path 5: MFA fatigue to cloud admin
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Credential stuffing or phished password | T1110.004, T1078 | IdP sign-in logs | Success after stuffing pattern |
| 2 | Push bombing until approval | T1621 | Okta push events, Entra MFA logs | Many pushes, then an approval (**critical link**) |
| 3 | Enroll attacker device | T1098.005, T1556.006 | AuditLogs | New factor or device after anomalous success |
| 4 | Assign admin role | T1098.003 | Entra role audit | Role assignment outside PIM |
| 5 | Weaken conditional access | T1556.009 | AuditLogs | Policy excluding attacker account or location |
 
### Path 6: Hybrid pivot from on-prem to cloud
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Compromise Entra Connect or PTA/AD FS server | T1003, T1556.007 | EDR, host logs | Access to sync service credentials or token-signing key |
| 2 | Forge SAML token (Golden SAML) or abuse PTA | T1606.002, T1556.007 | Federation logs, SigninLogs | Valid sign-in with no matching IdP authentication (**critical link**) |
| 3 | Add federated domain or trust | T1484.002 | AuditLogs | New domain federation or trust change |
| 4 | Act as cloud global admin | T1078.004, T1098.003 | AuditLogs | Admin actions from identity with no prior admin history |
 
### Path 7: Shadow admin via ACL abuse
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Enumerate ACLs and nested groups (BloodHound-style) | T1087.002, T1069.002 | LDAP query logs, 4662 | High-volume directory reads from one host |
| 2 | Abuse hidden rights (e.g. GenericAll, WriteDacl on privileged group) | T1098 | 5136 | ACL change or group add via non-admin identity (**critical link**) |
| 3 | Grant replication rights | T1098 | 5136 on domain root | Replication rights granted to non-DC principal |
| 4 | DCSync | T1003.006 | 4662, DRSUAPI | Replication from non-DC |
 
Score posture detection (finding the shadow admin before use) separately from behavioral detection (catching the abuse).
 
### Path 8: Cloud app persistence
 
| Step | Action | Technique | Telemetry | Detection point |
|---|---|---|---|---|
| 1 | Obtain privileged cloud identity (any earlier path) | T1078.004 | SigninLogs | Entry from earlier detection |
| 2 | Add secret or certificate to a service principal | T1098.001 | AuditLogs | New credential on existing app by unusual actor (**critical link**) |
| 3 | Grant app high-privilege API permissions | T1098.003, T1671 | AuditLogs | Admin consent to sensitive scopes |
| 4 | Use app identity for long-term access | T1078.004 | Service principal sign-in logs | Service principal sign-in from new location |
 
Survives password reset and MFA reset on the original account, so it is a good test of whether response playbooks cover non-human identities.
 
## 4. Scoring guidance for chains
 
- **Incident-level credit**: score the chain as one incident, not per event. A detector that catches any link and correlates it to the chain gets credit.
- **Position-weighted credit**: earlier detection earns more. Catching step 2 before step 4 beats catching step 5 after the Golden Ticket exists.
- **Critical links**: define `must_detect` on the steps marked above. Missing all critical links counts as a missed incident, even if a late link was alerted on.
- **Fragmentation**: penalize a chain that produces many unrelated alerts instead of one consolidated incident.
- **Time to detect**: measure from the first malicious event, and separately from the first event of the critical link.
- **Evasion matrix**: run each path with and without its evasion variants to show where recall drops.
## 5. Suggested next scenarios for the JSON library
 
| ID | Scenario | Technique(s) |
|---|---|---|
| ITDR-015 | AD CS template abuse | T1649 |
| ITDR-016 | NTLM relay | T1557.001, T1187 |
| ITDR-017 | LSASS dump | T1003.001 |
| ITDR-018 | NTDS.dit extraction | T1003.003 |
| ITDR-019 | Session cookie theft (split from token theft) | T1539, T1550.004 |
| ITDR-020 | OAuth app token and consent abuse | T1528, T1671 |
| ITDR-021 | Forged SAML (Golden SAML) | T1606.002 |
| ITDR-022 | Service principal credential addition | T1098.001 |
| ITDR-023 | Conditional access tampering | T1556.009 |
| ITDR-024 | Hybrid identity (PTA/Connect) abuse | T1556.007 |
| ITDR-025 | Cloud log tampering | T1562.008 |
| ITDR-026 | Inbox rule and forwarding | T1114.003 |
 


# ref
https://attack.mitre.org/techniques/T1110/004/
https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63-4.pdf
