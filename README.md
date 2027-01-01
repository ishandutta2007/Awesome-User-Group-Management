<p align="center">
  <img src="assets/banner.svg" alt="Awesome User Group Management — Dynamic Rule-Based Groups, Nested RBAC/ABAC, SCIM 2.0 & Identity Governance" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 👥 Awesome User Group Management

## 🌐 Top User Group Management Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Enterprise Group Management, RBAC/ABAC, SCIM 2.0 & Identity Governance**  

*Focused on Dynamic Rule-Based Groups, Nested RBAC/ABAC Hierarchies, SCIM Group Push, Access Reviews & Identity Governance (IGA)*  

**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **User Group Management**. These tools automate group creation, dynamic attribute-based membership rules, nested group hierarchies, SCIM 2.0 group provisioning, time-bound access elevation, and periodic group access certifications across cloud apps, directories, and infrastructure.

**Category leaders** include Okta Group Management, Google Workspace, Microsoft Entra ID, JumpCloud, Rippling, OneLogin, Ping Identity, BetterCloud, ConductorOne, and Lumos.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Identity and Access Management (IAM), Identity Governance & Administration (IGA), LDAP/POSIX group directories, and relationship-based authorization engines — ideal for IAM architects, platform engineers, SecOps teams, and developers building multi-tenant group systems.

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites or repositories.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#%EF%B8%8F-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#%EF%B8%8F-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and Identity Governance & Administration (IGA) market—which underpins enterprise user group management—is estimated at **$20B–$25B+ annually**, growing at a ~12–15% CAGR. The sector is **moderately fragmented**: hyperscalers and major IdPs (Microsoft, Google, Okta) anchor core directory and SSO infrastructure, while specialized IGA, SaaS management, and developer-first platforms (SailPoint, ConductorOne, Lumos, WorkOS) compete on automated access reviews, just-in-time elevation, and SCIM synchronization.

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Workspace Groups](https://google.com)** | Enterprise collaboration and identity directory offering dynamic Cloud Identity security groups, nested mailing lists, automated membership queries, and organizational units. | `$7/user/mo` (Business Starter) | `14-day free trial, up to 10 users` | `~$350B+ rev (Alphabet / Google)` |
| **[Microsoft Entra ID Groups](https://microsoft.com)** | Cloud IAM service providing dynamic user/device membership rules, Entra ID Privileged Identity Management (PIM) for Groups, access packages, and group-based licensing. | `$7/user/mo` (Entra ID P1) | `Free tier: up to 500,000 directory objects, basic user/group management` | `~$245B+ cloud rev (Microsoft)` |
| **[Rippling](https://rippling.com)** | Workforce and identity platform automating dynamic "Supergroups" driven by live HRIS attributes (department, title, location, manager) with instant downstream app sync. | `$8/user/mo` (Core Platform) | `14-day guided demo/trial (no permanent free tier)` | `$13.5B valuation` |
| **[SailPoint Identity Security Cloud](https://sailpoint.com)** | Enterprise IGA platform providing AI-driven peer group analysis, role mining, policy-enforced group provisioning, and automated access certifications. | `$75,000/yr` (entry enterprise) | `30-day guided enterprise trial/POC` | `$12B+ valuation / $1.2B+ ARR` |
| **[Ping Identity (PingOne & PingDirectory)](https://pingidentity.com)** | Enterprise identity suite supporting high-scale static, dynamic, and virtual LDAP/SCIM groups with fine-grained delegated administration and policy rules. | `$4.50/user/mo` (Workforce Essential) | `30-day free trial, full PingOne cloud features` | `$2.8B acquisition valuation` |
| **[Okta Group Management](https://okta.com)** | Cloud identity platform supporting dynamic attribute-based group rules, nested group flattening, app-specific Group Push via SCIM, and delegated group administration. | `$6/user/mo` (Starter, `$1,500/yr` min) | `30-day free trial, full Workforce Identity features` | `~$2.6B ARR` |
| **[JumpCloud](https://jumpcloud.com)** | Open directory platform unifying user and device groups across LDAP, RADIUS Wi-Fi, macOS/Windows/Linux systems, and SAML/SCIM cloud applications. | `$9/user/mo` (Device Mgmt) / `$11/user/mo` (SSO) | `30-day free trial, full platform access` | `$2.56B valuation` |
| **[WorkOS Directory Sync](https://workos.com)** | Developer platform exposing normalized SCIM group memberships and real-time webhook events (`dsync.group.user_added`) across enterprise identity providers. | `$125/mo` per connection (1–15) | `Free for up to 1,000,000 MAUs (SSO); Directory Sync paid per connection` | `$500M+ valuation` |
| **[OneLogin](https://oneidentity.com)** | Cloud IAM solution pairing dynamic Role and Group mappings with rule-based attribute conditions to automate user entitlement assignment and directory sync. | `$3/user/mo` (Basic) | `30-day free trial, up to 50 users` | `~$200M+ est. rev (One Identity)` |
| **[BetterCloud](https://bettercloud.com)** | SaaS management platform orchestrating automated cross-application group membership workflows, zero-touch onboarding/offboarding, and SaaS group audits. | `~$10/user/mo` (est. entry SMP) | `14-day guided demo/trial (no permanent free tier)` | `~$100M+ est. ARR` |
| **[Lumos](https://lumos.com)** | Autonomous identity governance and AppStore platform automating self-service group access workflows, time-bound permissions, and periodic user access reviews. | `$1,000/mo` (Starter, unlimited seats) | `14-day guided trial/POC` | `$35M+ funding / ~$15M est. ARR` |
| **[ConductorOne](https://conductorone.com)** | Modern Identity Governance and Access Control platform enabling Slack/Teams-based just-in-time group access requests, automated approvals, and compliance reviews. | `$4,300/yr` (entry annual) | `Free open-source Baton CLI; 14-day SaaS trial` | `$27M+ funding / ~$10M est. ARR` |



## 🛠️ Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source IAM server featuring hierarchical nested groups, group attributes, default groups, fine-grained group admin permissions, and OIDC/SAML group claim mappers.

- **[Better Auth (Organization Plugin)](https://github.com/better-auth/better-auth)** [![GitHub_Stars](https://img.shields.io/github/stars/better-auth/better-auth?style=social&color=white)](https://github.com/better-auth/better-auth/stargazers)  
  TypeScript authentication framework featuring a built-in Organization and Teams plugin for managing multi-tenant member roles, invitations, and dynamic permissions.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider supporting parent-child group hierarchies, dynamic group binding via Python policy expressions, and SCIM 2.0 group provisioning.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Identity-native infrastructure access platform for mapping upstream IdP user groups into time-bound, just-in-time Access Requests for SSH, Kubernetes, and databases.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Authorization library for embedding RBAC with domains/tenants and hierarchical role/group inheritance directly inside Go, Node.js, Python, and Rust apps.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native open-source identity platform with multi-tenant organizations, project role assignments, and event-sourced audit trails for every membership change.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  UI-first open-source IAM platform providing hierarchical organization/group trees, RBAC role assignments, and multi-application group synchronization.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose policy engine for evaluating Rego authorization policies directly against JWT `groups` claims and external group bundles.

- **[SpiceDB (AuthZed)](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, horizontally scalable Zanzibar-style permissions database built to compute transitive group memberships and fine-grained resource access in milliseconds.

- **[LLDAP (Light LDAP)](https://github.com/lldap/lldap)** [![GitHub_Stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers)  
  Lightweight, opinionated authentication server written in Rust offering a clean web UI and GraphQL API for managing users, groups, and custom group attributes.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF sandbox authorization engine inspired by Google Zanzibar, ideal for modeling complex nested user groups, team hierarchies, and inherited permissions at scale.

- **[Permify](https://github.com/Permify/permify)** [![GitHub_Stars](https://img.shields.io/github/stars/Permify/permify?style=social&color=white)](https://github.com/Permify/permify/stargazers)  
  Open-source authorization service and modeling language designed to manage multi-tenant organizations, nested groups, and role-based access rules.

- **[Kanidm](https://github.com/kanidm/kanidm)** [![GitHub_Stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  Modern, security-hardened identity management server built in Rust featuring nested group resolution, POSIX group GID mapping, and role-based delegated group management.

- **[Ory Keto](https://github.com/ory/keto)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/keto?style=social&color=white)](https://github.com/ory/keto/stargazers)  
  Cloud-native open-source permissions and access control server implementing Zanzibar relationship tuples for nested teams, groups, and RBAC hierarchies.

- **[FreeIPA](https://github.com/freeipa/freeipa)** [![GitHub_Stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  Integrated Linux security domain combining 389 Directory Server and MIT Kerberos with nested user groups, host groups, automember rules, and HBAC/sudo policies.

- **[Samba Active Directory](https://github.com/samba-team/samba)** [![GitHub_Stars](https://img.shields.io/github/stars/samba-team/samba?style=social&color=white)](https://github.com/samba-team/samba/stargazers)  
  Open-source Active Directory Domain Controller implementing Windows Security Groups, Distribution Groups, nested group token calculation, and Group Policy Objects (GPOs).

- **[SSSD (System Security Services Daemon)](https://github.com/SSSD/sssd)** [![GitHub_Stars](https://img.shields.io/github/stars/SSSD/sssd?style=social&color=white)](https://github.com/SSSD/sssd/stargazers)  
  System daemon for resolving nested AD/LDAP groups and caching POSIX group memberships on Linux hosts.

- **[OpenLDAP](https://github.com/openldap/openldap)** [![GitHub_Stars](https://img.shields.io/github/stars/openldap/openldap?style=social&color=white)](https://github.com/openldap/openldap/stargazers)  
  Foundational open-source LDAP implementation featuring the `dynlist` overlay for dynamic attribute-driven group expansion and `memberOf` reverse group membership tracking.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Comprehensive open-source Identity Governance and Administration (IGA) engine offering organizational tree structures, dynamic role/group inducements, and access certification campaigns.

- **[Apache Syncope](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Open-source digital identity manager providing static and dynamic group membership conditions, group ownership delegation, and bidirectional LDAP/SCIM/SQL propagation.

- **[389 Directory Server](https://github.com/389ds/389-ds-base)** [![GitHub_Stars](https://img.shields.io/github/stars/389ds/389-ds-base?style=social&color=white)](https://github.com/389ds/389-ds-base/stargazers)  
  High-performance enterprise LDAPv3 server supporting static groups (`groupOfNames`), dynamic LDAP URL groups (`groupOfURLs`), and the Auto Membership plugin.

- **[Apache SCIMple](https://github.com/apache/directory-scimple)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/directory-scimple?style=social&color=white)](https://github.com/apache/directory-scimple/stargazers)  
  Java implementation for building standards-compliant SCIM 2.0 `/Groups` endpoints with patch operations (`add`, `remove`, `replace`).

- **[Grouper (Internet2)](https://github.com/Internet2/grouper)** [![GitHub_Stars](https://img.shields.io/github/stars/Internet2/grouper?style=social&color=white)](https://github.com/Internet2/grouper/stargazers)  
  Enterprise open-source access management system built specifically for complex academic and enterprise group hierarchies, composite groups (set intersections/complements), and attestations.

- **[Baton (ConductorOne)](https://github.com/ConductorOne/baton)** [![GitHub_Stars](https://img.shields.io/github/stars/ConductorOne/baton?style=social&color=white)](https://github.com/ConductorOne/baton/stargazers)  
  Open-source CLI and SDK framework for syncing users, groups, and entitlements across SaaS apps and infrastructure into standardized C1Z identity graphs for access reviews.

- **[COmanage Registry](https://github.com/Internet2/comanage-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/Internet2/comanage-registry?style=social&color=white)](https://github.com/Internet2/comanage-registry/stargazers)  
  Open-source collaborative identity and group registry enabling decentralized enrollment flows, expiration dates on group memberships, and LDAP/SCIM provisioning.

> 🧩 **Frameworks for building custom systems**: Combine **Keycloak** or **Authentik** with **FreeIPA / LLDAP**, **OpenFGA**, and **Baton** to build a complete open-source user group management, dynamic RBAC, and access governance platform.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-User-Group-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-User-Group-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome User Group Management**! If you found this curated list helpful for your IAM, RBAC, or SCIM architecture:

- ⭐ **Star** this repository to help others discover it.
- 🍴 **Fork** it to customize or contribute new tools.
- 📢 **Share** it with your engineering, security, and platform teams.

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github" alt="Sponsor on GitHub" /></a>
