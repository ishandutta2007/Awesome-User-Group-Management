# Awesome-User-Group-Management

# Top User Group Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dynamic Rule-Based Groups, Nested RBAC/ABAC Hierarchies, SCIM Group Push, Access Reviews & Identity Governance*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **User Group Management**. These tools automate group creation, dynamic attribute-based membership rules, nested group hierarchies, SCIM 2.0 group provisioning, time-bound access elevation, and periodic group access certifications across cloud apps, directories, and infrastructure.

**Examples** include Okta Group Management, Google Workspace, Microsoft Entra ID, JumpCloud, Rippling, OneLogin, Ping Identity, BetterCloud, ConductorOne, and Lumos (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Identity and Access Management (IAM), Identity Governance & Administration (IGA), LDAP/POSIX group directories, and relationship-based authorization engines — ideal for IAM architects, platform engineers, SecOps teams, and developers building multi-tenant group systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Okta Group Management](https://okta.com)**  
  Cloud identity platform supporting dynamic attribute-based group rules, nested group flattening, app-specific Group Push via SCIM, and delegated group administration.

- **[Google Workspace Groups](https://google.com)**  
  Enterprise collaboration and identity directory offering dynamic Cloud Identity security groups, nested mailing lists, automated membership queries, and organizational units.

- **[Microsoft Entra ID Groups](https://microsoft.com)**  
  Cloud IAM service providing dynamic user/device membership rules, Entra ID Privileged Identity Management (PIM) for Groups, access packages, and group-based licensing.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform unifying user and device groups across LDAP, RADIUS Wi-Fi, macOS/Windows/Linux systems, and SAML/SCIM cloud applications.

- **[Rippling](https://rippling.com)**  
  Workforce and identity platform automating dynamic "Supergroups" driven by live HRIS attributes (department, title, location, manager) with instant downstream app sync.

- **[OneLogin](https://oneidentity.com)**  
  Cloud IAM solution pairing dynamic Role and Group mappings with rule-based attribute conditions to automate user entitlement assignment and directory sync.

- **[Ping Identity (PingOne & PingDirectory)](https://pingidentity.com)**  
  Enterprise identity suite supporting high-scale static, dynamic, and virtual LDAP/SCIM groups with fine-grained delegated administration and policy rules.

- **[BetterCloud](https://bettercloud.com)**  
  SaaS management platform orchestrating automated cross-application group membership workflows, zero-touch onboarding/offboarding, and SaaS group audits.

- **[ConductorOne](https://conductorone.com)**  
  Modern Identity Governance and Access Control platform enabling Slack/Teams-based just-in-time group access requests, automated approvals, and compliance reviews.

- **[Lumos](https://lumos.com)**  
  Autonomous identity governance and AppStore platform automating self-service group access workflows, time-bound permissions, and periodic user access reviews.

- **[SailPoint Identity Security Cloud](https://sailpoint.com)**  
  Enterprise IGA platform providing AI-driven peer group analysis, role mining, policy-enforced group provisioning, and automated access certifications.

- **[WorkOS Directory Sync](https://workos.com)**  
  Developer platform exposing normalized SCIM group memberships and real-time webhook events (`dsync.group.user_added`) across enterprise identity providers.

## Open-Source GitHub Projects

- **[Keycloak](https://github.com)**  
  Enterprise open-source IAM server featuring hierarchical nested groups, group attributes, default groups, fine-grained group admin permissions, and OIDC/SAML group claim mappers.

- **[Authentik](https://github.com)**  
  Flexible open-source Identity Provider supporting parent-child group hierarchies, dynamic group binding via Python policy expressions, and SCIM 2.0 group provisioning.

- **[MidPoint (Evolveum)](https://github.com)**  
  Comprehensive open-source Identity Governance and Administration (IGA) engine offering organizational tree structures, dynamic role/group inducements, and access certification campaigns.

- **[Apache Syncope](https://github.com)**  
  Open-source digital identity manager providing static and dynamic group membership conditions, group ownership delegation, and bidirectional LDAP/SCIM/SQL propagation.

- **[FreeIPA](https://github.com)**  
  Integrated Linux security domain combining 389 Directory Server and MIT Kerberos with nested user groups, host groups, automember rules, and HBAC/sudo policies.

- **[389 Directory Server](https://github.com)**  
  High-performance enterprise LDAPv3 server supporting static groups (`groupOfNames`), dynamic LDAP URL groups (`groupOfURLs`), and the Auto Membership plugin.

- **[OpenLDAP](https://github.com)**  
  Foundational open-source LDAP implementation featuring the `dynlist` overlay for dynamic attribute-driven group expansion and `memberOf` reverse group membership tracking.

- **[Samba Active Directory](https://github.com)**  
  Open-source Active Directory Domain Controller implementing Windows Security Groups, Distribution Groups, nested group token calculation, and Group Policy Objects (GPOs).

- **[LLDAP (Light LDAP)](https://github.com)**  
  Lightweight, opinionated authentication server written in Rust offering a clean web UI and GraphQL API for managing users, groups, and custom group attributes.

- **[Kanidm](https://github.com)**  
  Modern, security-hardened identity management server built in Rust featuring nested group resolution, POSIX group GID mapping, and role-based delegated group management.

- **[ZITADEL](https://github.com)**  
  Cloud-native open-source identity platform with multi-tenant organizations, project role assignments, and event-sourced audit trails for every membership change.

- **[Casdoor](https://github.com)**  
  UI-first open-source IAM platform providing hierarchical organization/group trees, RBAC role assignments, and multi-application group synchronization.

- **[OpenFGA](https://github.com)**  
  CNCF sandbox authorization engine inspired by Google Zanzibar, ideal for modeling complex nested user groups, team hierarchies, and inherited permissions at scale.

- **[SpiceDB (AuthZed)](https://github.com)**  
  Open-source, horizontally scalable Zanzibar-style permissions database built to compute transitive group memberships and fine-grained resource access in milliseconds.

- **[Ory Keto](https://github.com)**  
  Cloud-native open-source permissions and access control server implementing Zanzibar relationship tuples for nested teams, groups, and RBAC hierarchies.

- **[Permify](https://github.com)**  
  Open-source authorization service and modeling language designed to manage multi-tenant organizations, nested groups, and role-based access rules.

- **[Grouper (Internet2)](https://github.com)**  
  Enterprise open-source access management system built specifically for complex academic and enterprise group hierarchies, composite groups (set intersections/complements), and attestations.

- **[COmanage Registry](https://github.com)**  
  Open-source collaborative identity and group registry enabling decentralized enrollment flows, expiration dates on group memberships, and LDAP/SCIM provisioning.

- **[Baton (ConductorOne)](https://github.com)**  
  Open-source CLI and SDK framework for syncing users, groups, and entitlements across SaaS apps and infrastructure into standardized C1Z identity graphs for access reviews.

- **[Better Auth (Organization Plugin)](https://github.com)**  
  TypeScript authentication framework featuring a built-in Organization and Teams plugin for managing multi-tenant member roles, invitations, and dynamic permissions.

### Additional Strong Open-Source Options

- **[Open Policy Agent (OPA)](https://github.com)** for evaluating Rego authorization policies directly against JWT `groups` claims and external group bundles.
- **[Casbin](https://github.com)** for embedding RBAC with domains/tenants and hierarchical role/group inheritance directly inside Go, Node.js, Python, and Rust apps.
- **[Apache SCIMple](https://github.com)** for building standards-compliant SCIM 2.0 `/Groups` endpoints with patch operations (`add`, `remove`, `replace`).
- **[Teleport](https://github.com)** for mapping upstream IdP user groups into time-bound, just-in-time Access Requests for SSH, Kubernetes, and databases.
- **[SSSD (System Security Services Daemon)](https://github.com)** for resolving nested AD/LDAP groups and caching POSIX group memberships on Linux hosts.

**Frameworks for building custom systems**: Combine **Keycloak** or **Authentik** with **FreeIPA / LLDAP**, **OpenFGA**, and **Baton** to build a complete open-source user group management, dynamic RBAC, and access governance platform.
