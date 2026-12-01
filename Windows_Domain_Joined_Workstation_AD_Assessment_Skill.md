# Windows Domain-Joined Workstation Security Assessment

## AI Skill Specification for Active Directory VAPT & Red Team Readiness

**Version:** 1.0\
**Purpose:** A structured, repeatable assessment playbook for a Windows
laptop supplied by a client and joined to its Active Directory (AD)
domain.\
**Primary mode:** Read-only discovery and configuration assessment.\
**Audience:** Authorized VAPT, internal security assessment, purple-team
and red-team professionals.

------------------------------------------------------------------------

## 1. Mission and expected outcome

When a client hands over a domain-joined Windows workstation, assess the
workstation and its observable relationship with the AD environment.
Build a defensible baseline that can support later, separately
authorized AD infrastructure testing.

The assessment must:

1.  Identify the endpoint, its operating-system state and management
    status.
2.  Record the logged-on identity, local groups, privileges and domain
    membership.
3.  Map the endpoint's network, DNS, domain-controller and
    authentication context.
4.  Review effective Group Policy and security controls.
5.  Assess endpoint hardening, credential protection, logging, patching
    and application exposure.
6.  Review local privilege boundaries, services, scheduled tasks,
    file/registry permissions and remote-management configuration.
7.  Identify observable AD, PKI, hybrid-identity and
    enterprise-management components.
8.  Record what could and could not be verified from the supplied
    workstation.
9.  Preserve evidence, timestamps, hashes and collection provenance.
10. Avoid changing the client environment during baseline collection.

**Important limitation:** A workstation assessment is not a complete
domain assessment. Domain-wide ACLs, trusts, replication, AD CS
templates, domain-controller configuration, identity lifecycle and
attack paths may require approved access to domain controllers,
directory data, management consoles or a separate assessment account.

------------------------------------------------------------------------

## 2. Authorization, scope and safety gates

Before running any collection or test, the AI skill must verify that the
engagement documentation permits the activity.

### 2.1 Required engagement inputs

-   Written authorization and named approving authority.
-   Client organization and assessment identifier.
-   In-scope domain names, forests, endpoints, IP ranges and sites.
-   Explicitly authorized testing dates and time windows.
-   Whether the engagement is black-box, grey-box or white-box.
-   Whether the supplied endpoint is a production device, test device or
    dedicated assessment device.
-   Permitted accounts and privilege level.
-   Permitted tools, scripts and software installation rules.
-   Whether active network discovery is allowed.
-   Whether authentication testing is allowed and its rate limits.
-   Whether password auditing, Kerberos testing, AD CS testing, lateral
    movement simulation or privilege-escalation validation are
    separately authorized.
-   Explicit exclusions and prohibited systems.
-   Client emergency contact and stop-work procedure.
-   Evidence retention, encryption, transfer and deletion requirements.

### 2.2 Default-safe operating rules

Unless explicitly approved otherwise:

-   Use read-only discovery and configuration queries.
-   Do not change registry values, GPOs, services, firewall rules,
    routes, DNS settings, certificates or account settings.
-   Do not disable, stop, bypass or tamper with Defender, EDR, logging,
    monitoring, application control or security agents.
-   Do not dump LSASS, SAM, SECURITY or SYSTEM secrets; do not extract
    password hashes, tickets, tokens, cookies, private keys or saved
    passwords.
-   Do not perform password spraying, brute force, AS-REP roasting,
    Kerberoasting, relay, coercion, ticket forging, DCSync,
    exploitation, persistence or lateral movement as part of baseline
    collection.
-   Do not enumerate or copy personal files, mailbox contents, browser
    histories or unrelated user data.
-   Do not scan beyond the approved scope.
-   Do not install agents, drivers, packages or tools without client
    approval.
-   Do not reboot, log off users, interrupt business services or run
    resource-intensive scans without approval.
-   Stop if unexpected instability, security alerts, service degradation
    or out-of-scope access occurs.

### 2.3 Activity classification

Label every test as one of:

-   **READ_ONLY:** Local query or configuration review with no intended
    state change.
-   **LOW_IMPACT_ACTIVE:** Limited connectivity or service check, only
    when authorized.
-   **CONTROLLED_VALIDATION:** A narrowly scoped validation requiring
    explicit approval and a rollback/stop plan.
-   **NOT_PERFORMED:** Out of scope, unavailable, unsafe or requiring
    additional access.

The AI must never silently upgrade an activity from one class to
another.

------------------------------------------------------------------------

## 3. Pre-collection preparation

-   [ ] Confirm written authorization and scope.
-   [ ] Confirm endpoint asset ID and client custodian.
-   [ ] Record date/time and time zone.
-   [ ] Confirm whether the workstation may be connected to corporate
    LAN, VPN or both.
-   [ ] Confirm whether internet access is permitted.
-   [ ] Confirm whether the assessment account is standard or
    privileged.
-   [ ] Confirm whether PowerShell is permitted and whether script
    execution is restricted.
-   [ ] Confirm approved output location and encryption method.
-   [ ] Confirm whether removable media is prohibited.
-   [ ] Confirm whether evidence may contain usernames, internal
    hostnames or IP addresses.
-   [ ] Create a unique assessment ID and evidence directory.
-   [ ] Record the collector name, tool/script version and execution
    method.
-   [ ] Record any client-provided endpoint baseline or hardening
    standard.

**Do not assume that possession of the laptop grants permission to test
every reachable system.**

------------------------------------------------------------------------

# 4. Workstation assessment checklist

## 4.1 Asset identity and hardware inventory

Collect:

-   [ ] Hostname and fully qualified computer name.
-   [ ] Manufacturer, model, serial number and asset tag.
-   [ ] BIOS/UEFI vendor, version and release date.
-   [ ] CPU model, architecture, cores and logical processors.
-   [ ] Installed memory and memory configuration where available.
-   [ ] Physical disks, capacity, type and health indicators exposed to
    the OS.
-   [ ] Volumes, partitions, filesystem types and free space.
-   [ ] TPM presence, version, readiness and status.
-   [ ] Secure Boot status.
-   [ ] Virtualization status and hypervisor indicators.
-   [ ] Docking station and peripheral inventory where relevant.
-   [ ] Connected removable storage devices, limited to device metadata.
-   [ ] Battery and power configuration for laptops.
-   [ ] Device time, time zone and clock synchronization source.

Assess:

-   Asset inventory accuracy.
-   Unsupported or obsolete hardware.
-   TPM/Secure Boot availability and enforcement.
-   Unexpected removable storage or peripheral exposure.
-   Whether device identity matches the client's asset register.

## 4.2 Windows operating-system baseline

Collect:

-   [ ] Windows product name, edition and installation type.
-   [ ] Version, build and revision/UBR.
-   [ ] 32-bit/64-bit architecture.
-   [ ] Installation date and last boot time.
-   [ ] OS servicing channel and lifecycle support status.
-   [ ] Activation status where relevant.
-   [ ] Current logged-on sessions (metadata only).
-   [ ] Pending reboot indicators.
-   [ ] Windows Update configuration and update history.
-   [ ] Installed hotfixes and cumulative update level.
-   [ ] System locale and time zone.
-   [ ] Power plan and sleep/lock settings.
-   [ ] Windows Recovery Environment status.
-   [ ] VBS and Hyper-V related state.

Assess:

-   Supported OS/build and patch currency.
-   Security updates missing or pending.
-   Unusual build configuration.
-   Insecure time configuration that could affect domain authentication.
-   Whether the endpoint is overdue for reboot or servicing.

## 4.3 Domain membership and identity context

Collect only information visible to the assessment account:

-   [ ] Domain-joined, Entra-joined, hybrid-joined or workgroup status.
-   [ ] Domain DNS name and NetBIOS name.
-   [ ] Computer account name and domain relationship status.
-   [ ] Current user name, domain and UPN.
-   [ ] User SID and computer SID where available.
-   [ ] Computer FQDN and directory distinguished name if exposed.
-   [ ] Current logon type and logon session metadata.
-   [ ] Domain controller currently used by the workstation.
-   [ ] Site name and subnet/site mapping if available.
-   [ ] Global Catalog discovery result where authorized.
-   [ ] Domain trust information only through approved, read-only
    visibility.
-   [ ] Secure channel health status.
-   [ ] Domain join and last secure-channel contact indicators.
-   [ ] Computer account password age only if safely available.
-   [ ] User account enabled/disabled and expiry metadata only if
    permitted.
-   [ ] Logon restrictions and account policy indicators where visible.

Assess:

-   Unexpected workgroup or hybrid-join state.
-   Secure-channel failures.
-   Incorrect site/DC affinity.
-   Excessive privilege of the assessment identity.
-   Stale or duplicated endpoint identity indicators.
-   Domain authentication failures or clock skew.

Do not retrieve or export authentication secrets.

## 4.4 User and group membership

Collect:

-   [ ] Current user's direct group memberships.
-   [ ] Nested group memberships where safely available.
-   [ ] Local Administrators members.
-   [ ] Remote Desktop Users members.
-   [ ] Remote Management Users members.
-   [ ] Backup Operators, Event Log Readers and other sensitive local
    groups.
-   [ ] Local user account names, enabled state and description, where
    permitted.
-   [ ] Built-in Guest and Administrator account status.
-   [ ] Local group descriptions and membership.
-   [ ] User rights assignments relevant to logon, service, backup,
    restore and debugging.
-   [ ] Whether the current user is a local administrator.
-   [ ] Whether privileged group membership is inherited or assigned
    directly, if determinable.

Assess:

-   Excessive local administrator membership.
-   Stale or unknown local accounts.
-   Unexpected membership in sensitive local groups.
-   Service or support accounts with interactive logon rights.
-   Separation between standard-user and administrative accounts.
-   Whether privileged access is granted through approved groups.

Avoid collecting password material or attempting to authenticate as
other users.

## 4.5 Network interfaces and connectivity configuration

Collect:

-   [ ] All active and inactive network adapters.
-   [ ] Adapter name, description, MAC address and status.
-   [ ] IPv4 and IPv6 addresses and prefixes.
-   [ ] Default gateways and interface metrics.
-   [ ] DHCP enabled state, DHCP server and lease details.
-   [ ] DNS server list and DNS suffix/search list.
-   [ ] Connection-specific DNS suffix.
-   [ ] Routing table.
-   [ ] ARP/neighbor cache metadata.
-   [ ] Active TCP/UDP connection metadata.
-   [ ] Listening ports and owning process metadata.
-   [ ] Proxy and WinHTTP proxy configuration.
-   [ ] VPN client presence and connected state.
-   [ ] Network profile category (Domain/Private/Public).
-   [ ] Wi-Fi adapter capabilities and current SSID, if relevant.
-   [ ] Firewall profile state.
-   [ ] Network location awareness status.
-   [ ] IPv6 configuration and transition technologies.
-   [ ] Hosts file metadata and non-default entries, without collecting
    unrelated content.

Assess:

-   Multiple or unexpected default gateways.
-   DNS servers outside approved infrastructure.
-   Unexpected proxy or VPN configuration.
-   Public network profile while on a corporate network.
-   Exposed listeners and unnecessary services.
-   IPv6/IPv4 policy inconsistencies.
-   Routes that appear to bypass expected segmentation.

Do not conduct broad subnet discovery unless separately authorized.

## 4.6 DNS and domain service discovery

Collect:

-   [ ] Configured DNS resolvers.
-   [ ] Domain DNS suffix and search list.
-   [ ] Domain controller locator results.
-   [ ] LDAP, Kerberos and Global Catalog SRV record availability.
-   [ ] Name resolution results for approved domain services.
-   [ ] DNS registration status of the endpoint.
-   [ ] DNS cache metadata only where relevant.
-   [ ] Secure dynamic update configuration if visible.
-   [ ] DNS over HTTPS or other managed resolver policy indicators.

Assess:

-   Incorrect or untrusted DNS resolver use.
-   Missing or inconsistent AD service records.
-   DNS resolution failures affecting authentication.
-   Split-DNS or VPN DNS behavior inconsistent with client design.
-   Unapproved resolver overrides.

Do not perform DNS zone transfers or enumerate unrelated namespaces
without explicit authorization.

## 4.7 Effective Group Policy

Collect:

-   [ ] Resultant Set of Policy (RSoP) summary.
-   [ ] Applied computer GPO names and identifiers.
-   [ ] Applied user GPO names and identifiers.
-   [ ] GPO processing order and status.
-   [ ] GPO processing errors and denied policies, with reasons.
-   [ ] Security Options.
-   [ ] Account and password policy settings visible to the endpoint.
-   [ ] User Rights Assignment.
-   [ ] Audit Policy and Advanced Audit Policy.
-   [ ] Windows Defender policy.
-   [ ] Firewall policy.
-   [ ] PowerShell policy and logging settings.
-   [ ] Windows Update policy.
-   [ ] AppLocker and WDAC policy indicators.
-   [ ] Credential protection policy.
-   [ ] Removable storage policy.
-   [ ] Screen lock and inactivity timeout.
-   [ ] RDP and remote management policy.
-   [ ] Browser and application management policy.
-   [ ] Logon/startup script references (metadata and approved script
    identity only).
-   [ ] Drive mapping and folder redirection policy indicators.
-   [ ] Local group management policy.
-   [ ] LAPS policy/deployment indicators.

Assess:

-   Missing or unexpectedly un-applied security GPOs.
-   Conflicting policy settings.
-   GPO processing failures.
-   Weak password/lockout policy where visible.
-   Inadequate audit policy.
-   Insecure local administrator management.
-   Inconsistent endpoint hardening.
-   Policies that weaken Defender, firewall, PowerShell or credential
    protection.

Do not edit or refresh policies in a way that changes state unless
approved.

## 4.8 Windows Defender, EDR and endpoint protection

Collect:

-   [ ] Microsoft Defender Antivirus installation and service status.
-   [ ] Real-time protection state.
-   [ ] Behavior monitoring state.
-   [ ] Cloud-delivered protection state.
-   [ ] PUA protection state.
-   [ ] Tamper Protection state, if visible.
-   [ ] Security intelligence version and age.
-   [ ] Scan configuration and last scan metadata.
-   [ ] Exclusion metadata (paths/processes/extensions) subject to
    client approval.
-   [ ] Firewall integration status.
-   [ ] Attack Surface Reduction rule state and mode.
-   [ ] Controlled Folder Access state.
-   [ ] SmartScreen and reputation-based protection state.
-   [ ] EDR product and sensor health metadata.
-   [ ] EDR onboarding/tenant indicator only if permitted.
-   [ ] Other endpoint protection products and service status.
-   [ ] Security agent version and last update.
-   [ ] Security event/log source availability.

Assess:

-   Disabled or unhealthy protection components.
-   Broad or risky exclusions.
-   Outdated signatures or agents.
-   ASR rules configured only in audit or disabled mode.
-   Conflicts between multiple security products.
-   Missing endpoint telemetry.
-   Unapproved security-control changes.

**Never disable, evade, uninstall, tamper with or test bypasses against
endpoint protection during baseline collection.**

## 4.9 Credential protection and authentication hardening

Collect configuration state only:

-   [ ] Credential Guard state.
-   [ ] LSA protection / RunAsPPL state.
-   [ ] VBS and HVCI state.
-   [ ] Cached interactive logon policy value.
-   [ ] Windows Hello for Business deployment indicators.
-   [ ] Smart card policy indicators.
-   [ ] NTLM policy and audit configuration.
-   [ ] Kerberos encryption policy indicators.
-   [ ] LDAP signing policy.
-   [ ] LDAP channel binding policy.
-   [ ] SMB signing policy.
-   [ ] Restricted Admin mode policy.
-   [ ] Remote Credential Guard policy.
-   [ ] WDigest configuration state.
-   [ ] Credential provider inventory and policy.
-   [ ] Local Security Authority configuration.
-   [ ] Protected Users policy indicators where visible.
-   [ ] MFA enforcement indicators (do not infer actual enforcement
    solely from endpoint state).

Assess:

-   Credential Guard absent where required.
-   LSA protection not enabled where required.
-   Legacy authentication allowed contrary to baseline.
-   Weak or legacy Kerberos encryption policy.
-   LDAP signing/channel binding policy gaps.
-   SMB signing not enforced where required.
-   Insecure credential caching configuration.
-   Unapproved credential providers.

Do not dump LSASS, extract tickets, enumerate stored credentials, or
collect secrets.

## 4.10 Local Security Authority, UAC and Windows security settings

Collect:

-   [ ] UAC enablement and elevation behavior policy.
-   [ ] Admin Approval Mode configuration.
-   [ ] Built-in Administrator account policy.
-   [ ] Guest account policy.
-   [ ] Anonymous access restrictions.
-   [ ] Network access and sharing security settings.
-   [ ] Local security options.
-   [ ] Security baseline compliance indicators.
-   [ ] Windows Installer policy.
-   [ ] AlwaysInstallElevated policy state (both machine and user
    scope).
-   [ ] Secure desktop setting.
-   [ ] Interactive logon legal notice and lock settings.
-   [ ] Shutdown and removable media policies.
-   [ ] Device installation restrictions.
-   [ ] User Account Control notification configuration.

Assess policy against the client's benchmark (Microsoft Security
Baselines, CIS Benchmark or client standard). Record the benchmark
version and applicability.

## 4.11 Services, drivers and processes

Collect metadata:

-   [ ] Running process name, PID, path, owner and start time where
    available.
-   [ ] Windows service name, display name, status and startup type.
-   [ ] Service executable path and service account identity.
-   [ ] Service dependencies.
-   [ ] Driver name, version, signer and start mode.
-   [ ] Third-party services and drivers.
-   [ ] Security and management agent processes.
-   [ ] Services configured for automatic start.
-   [ ] Services running under privileged identities.
-   [ ] Services with missing or invalid binary paths.
-   [ ] Service recovery configuration.

Assess:

-   Unsupported or vulnerable drivers.
-   Unnecessary services.
-   Services running with excessive privileges.
-   Unquoted service path indicators.
-   Weak service binary or configuration permissions.
-   Untrusted or unsigned drivers.
-   Unexpected processes or services.
-   Service accounts with excessive rights.

Do not replace service binaries, change service configuration, stop
services or exploit service permissions during discovery.

## 4.12 Scheduled tasks, startup and persistence exposure

Collect:

-   [ ] Scheduled task name, path, author and description.
-   [ ] Task trigger and last/next run times.
-   [ ] Task action executable and arguments, after screening for
    secrets.
-   [ ] Task run-as identity and run level.
-   [ ] Task result/last-run status.
-   [ ] Startup applications and approved startup folders.
-   [ ] Run/RunOnce registry value names and target paths, with secret
    redaction.
-   [ ] Startup scripts and logon scripts by metadata.
-   [ ] Autorun entries from approved inventory tools.

Assess:

-   Tasks running as SYSTEM or privileged accounts without
    justification.
-   Tasks referencing missing or user-writable paths.
-   Untrusted executable locations.
-   Excessive task permissions.
-   Unexpected startup entries.
-   Unapproved persistence-like configuration.

Do not create, modify or trigger persistence mechanisms.

## 4.13 Filesystem, registry and application permissions

Review only approved system/application locations:

-   [ ] ACLs on service executable directories.
-   [ ] ACLs on scheduled task executable paths.
-   [ ] ACLs on approved application install directories.
-   [ ] ACLs on selected system configuration locations.
-   [ ] ACLs on approved shared working directories.
-   [ ] Sensitive configuration file permissions, without reading
    secrets.
-   [ ] Registry ACLs on selected service and application keys.
-   [ ] Temporary directory permissions.
-   [ ] ProgramData application subdirectory permissions.
-   [ ] Startup folder permissions.
-   [ ] System PATH and application PATH entries.
-   [ ] Writable directory indicators in privileged execution paths.

Assess:

-   Standard users able to modify privileged executable paths.
-   Overly broad write permissions.
-   Insecure registry permissions.
-   Secrets stored in configuration files (record path and evidence
    without copying secret values).
-   Untrusted PATH entries or directory precedence.

Do not recursively crawl the entire disk or collect user documents.

## 4.14 Installed software, packages and application attack surface

Collect:

-   [ ] Installed software name, version, publisher and install date.
-   [ ] 32-bit and 64-bit software inventory.
-   [ ] Microsoft Store application inventory where permitted.
-   [ ] Browsers and versions.
-   [ ] Office and productivity software versions.
-   [ ] Java, .NET, Python, Node.js and other runtimes.
-   [ ] Development tools and compilers.
-   [ ] Database clients and drivers.
-   [ ] SSH, RDP and remote support clients.
-   [ ] VPN clients.
-   [ ] Backup and synchronization agents.
-   [ ] Security and monitoring tools.
-   [ ] Software update mechanisms.
-   [ ] Unsupported, end-of-life or unpatched software.
-   [ ] Installed Windows capabilities and optional features.

Assess:

-   Vulnerable and unsupported applications.
-   Unapproved remote access tools.
-   Unnecessary developer tooling.
-   Insecure auto-update configuration.
-   Software installed outside managed deployment channels.
-   Duplicate or conflicting security software.

Do not exploit vulnerable software during inventory.

## 4.15 Windows Firewall and network exposure

Collect:

-   [ ] Domain, Private and Public firewall profile states.
-   [ ] Default inbound/outbound actions.
-   [ ] Active firewall rules and enabled state.
-   [ ] Rule direction, protocol, local/remote ports and address scope.
-   [ ] Rule program/service association.
-   [ ] Remote address scope and interface types.
-   [ ] Logging state, path and size.
-   [ ] IPsec policy indicators.
-   [ ] Listening sockets and owning process.
-   [ ] Network discovery and file/printer sharing state.
-   [ ] Remote management and RDP exposure.

Assess:

-   Firewall disabled on any profile.
-   Broad inbound allow rules.
-   Rules permitting access from any address unnecessarily.
-   Exposed administrative services.
-   Inconsistent profile policy.
-   Rules created by unapproved applications.
-   Missing firewall logging where required.

Do not alter firewall rules or perform port scans against other systems
unless approved.

## 4.16 SMB, shares and file services

Collect:

-   [ ] SMB client/server configuration.
-   [ ] SMB dialects and protocol support.
-   [ ] SMB signing configuration and negotiated state where available.
-   [ ] SMB encryption configuration.
-   [ ] SMB client connections and mapped drives.
-   [ ] Local shares and share metadata.
-   [ ] Share permissions where authorized.
-   [ ] NTFS permissions on approved shares/paths.
-   [ ] Guest/anonymous access policy indicators.
-   [ ] SMB client security policy.
-   [ ] Offline Files and DFS mapping metadata.
-   [ ] NetBIOS over TCP/IP state.

Assess:

-   SMBv1 enabled.
-   SMB signing not required where policy requires it.
-   Guest/anonymous access enabled.
-   Unnecessary shares.
-   Excessive share or NTFS permissions.
-   Broad access to administrative shares.
-   Insecure SMB exposure on untrusted network profiles.

Do not copy share contents or test write access destructively.

## 4.17 Remote access and management

Collect:

-   [ ] RDP enablement and NLA requirement.
-   [ ] RDP security layer and encryption configuration.
-   [ ] RDP user/group access policy.
-   [ ] Remote Assistance state.
-   [ ] WinRM service and listener metadata.
-   [ ] PowerShell remoting policy.
-   [ ] OpenSSH server/client presence and service status.
-   [ ] Remote registry service status.
-   [ ] Remote management tools and agents.
-   [ ] VPN configuration metadata and connection state.
-   [ ] Remote support software inventory.
-   [ ] Firewall rules for remote management.

Assess:

-   Unnecessary remote access services.
-   RDP enabled without NLA where required.
-   Excessive remote logon group membership.
-   WinRM/SSH exposure beyond approved management networks.
-   Unapproved remote support software.
-   Weak remote access configuration.

Do not attempt remote login or command execution against other systems
during baseline collection.

## 4.18 Certificates, trust stores and PKI client configuration

Collect metadata only:

-   [ ] Local Machine and Current User certificate store inventory.
-   [ ] Certificate subject, issuer, serial number and thumbprint.
-   [ ] Validity dates and expiration status.
-   [ ] Enhanced Key Usage and key usage.
-   [ ] Signature algorithm and public-key size.
-   [ ] Certificate chain and trust status.
-   [ ] Root and intermediate CA certificates.
-   [ ] Enterprise CA references visible to the endpoint.
-   [ ] Auto-enrollment policy indicators.
-   [ ] Certificate enrollment endpoint metadata.
-   [ ] Smart card and client-authentication certificate metadata.
-   [ ] Revocation checking configuration.
-   [ ] TLS protocol policy and Schannel configuration.

Assess:

-   Expired or weak certificates.
-   Weak signature algorithms or key sizes against current policy.
-   Unexpected trusted roots.
-   Inadequate revocation checking.
-   Auto-enrollment policy gaps.
-   Client certificates with inappropriate EKUs or excessive validity.

Never export private keys or PFX files. Do not enroll for certificates
or test AD CS escalation paths without separate explicit authorization.

## 4.19 TLS, Schannel and cryptographic configuration

Collect:

-   [ ] TLS 1.0/1.1/1.2/1.3 policy state where applicable.
-   [ ] SSL protocol policy state.
-   [ ] Cipher suite policy and ordering.
-   [ ] Schannel client/server protocol settings.
-   [ ] FIPS policy state.
-   [ ] .NET strong cryptography settings.
-   [ ] Certificate validation and revocation policy indicators.
-   [ ] Secure channel and time synchronization configuration.

Assess against the client's current cryptographic standard. Do not infer
server-side TLS posture from workstation registry settings alone.

## 4.20 PowerShell, scripting and application control

Collect:

-   [ ] Windows PowerShell versions and installed PowerShell 7 version.
-   [ ] PowerShell execution policy at machine/user/process scope.
-   [ ] Language mode.
-   [ ] Script Block Logging policy and event source availability.
-   [ ] Module Logging policy.
-   [ ] Transcription policy and output path metadata.
-   [ ] AMSI availability indicators.
-   [ ] AppLocker policy state and enforcement mode.
-   [ ] WDAC policy state and enforcement mode.
-   [ ] Constrained Language Mode indicators.
-   [ ] Windows Script Host policy.
-   [ ] Office macro policy.
-   [ ] Application control events and logs.

Assess:

-   Inadequate PowerShell logging.
-   Unrestricted scripting contrary to policy.
-   AppLocker/WDAC audit-only configuration where enforcement is
    required.
-   Unapproved script hosts or interpreters.
-   Insecure macro settings.

Do not test security-control bypasses or execute obfuscated payloads.

## 4.21 Event logging, auditing and monitoring

Collect metadata and bounded, approved log samples:

-   [ ] Security log enabled state, maximum size and retention behavior.
-   [ ] System and Application log configuration.
-   [ ] PowerShell Operational log.
-   [ ] Defender Operational log.
-   [ ] Group Policy Operational log.
-   [ ] Task Scheduler Operational log.
-   [ ] Windows Firewall log.
-   [ ] Terminal Services logs.
-   [ ] WLAN AutoConfig logs if relevant.
-   [ ] AppLocker and Code Integrity logs.
-   [ ] Sysmon presence, version and configuration metadata.
-   [ ] EDR telemetry health.
-   [ ] Audit Policy and Advanced Audit Policy.
-   [ ] Log forwarding/SIEM agent presence.
-   [ ] Time synchronization and event timestamp consistency.
-   [ ] Log retention and overwrite settings.

Review relevant event categories, where available and approved:

-   Logon/logoff and account logon.
-   Account management and group membership changes.
-   Privilege use and special logon.
-   Policy changes.
-   Process creation (if enabled).
-   Service installation and changes.
-   Scheduled task creation/change.
-   PowerShell execution and script block events.
-   Defender detections and configuration changes.
-   Firewall rule changes.
-   Device installation and removable media events.
-   RDP and remote interactive logons.
-   Kerberos/NTLM authentication diagnostics.
-   Group Policy processing failures.

Assess:

-   Required audit subcategories disabled.
-   Logs too small or overwritten too quickly.
-   No central forwarding.
-   Missing endpoint telemetry.
-   Time drift.
-   Evidence of suspicious changes, only within the approved review
    window.

Do not clear, alter, suppress or export unrestricted event logs. Redact
personal and sensitive information.

## 4.22 Browser and user productivity application security

Collect policy and version metadata only:

-   [ ] Browser names and versions.
-   [ ] Enterprise browser policy status.
-   [ ] Extension inventory (name, publisher, version, permissions where
    available).
-   [ ] Proxy and certificate policy.
-   [ ] Download and safe-browsing policy.
-   [ ] Password-manager deployment indicators.
-   [ ] Browser update policy.
-   [ ] Office version and update channel.
-   [ ] Office macro and trusted-location policy.
-   [ ] Protected View and attack-surface-reduction policy.
-   [ ] PDF reader versions and update state.
-   [ ] Collaboration client versions and update status.

Assess:

-   Unsupported browser or productivity software.
-   Unapproved or high-risk extensions.
-   Weak macro restrictions.
-   Insecure trusted locations.
-   Inadequate update policy.

Do not collect browser history, cookies, saved passwords, autofill data,
session tokens or personal documents.

## 4.23 Removable media, device control and data protection

Collect:

-   [ ] Removable storage policy.
-   [ ] USB storage installation and access policy.
-   [ ] Device Control/EDR policy indicators.
-   [ ] AutoPlay/AutoRun policy.
-   [ ] BitLocker removable-drive policy.
-   [ ] BitLocker OS and fixed-volume status.
-   [ ] Recovery-key escrow status indicator only (never collect the
    key).
-   [ ] DLP agent presence and health metadata.
-   [ ] Print and clipboard restriction policy indicators.
-   [ ] Data classification/labeling agent presence.

Assess:

-   Removable media unrestricted contrary to policy.
-   AutoRun enabled.
-   Encryption not required on portable media.
-   DLP agent missing or unhealthy.
-   Recovery key escrow not configured where required.

Do not copy data from removable media.

## 4.24 Backup, recovery and resilience

Collect metadata only:

-   [ ] Windows recovery environment status.
-   [ ] System restore configuration.
-   [ ] Backup agent presence and health.
-   [ ] Backup policy indicators.
-   [ ] OneDrive Known Folder Move or enterprise sync status.
-   [ ] File History status where used.
-   [ ] BitLocker recovery process documentation indicator.
-   [ ] Endpoint rebuild/recovery procedure reference supplied by
    client.

Assess:

-   No managed endpoint backup where required.
-   Recovery features disabled contrary to policy.
-   Backup agent unhealthy.
-   Inadequate endpoint recovery process.

Do not initiate restore, recovery, backup deletion or recovery-key
retrieval.

## 4.25 Cloud and hybrid identity

If applicable, collect:

-   [ ] Entra ID join state.
-   [ ] Hybrid join state.
-   [ ] Intune/MDM enrollment state.
-   [ ] Device compliance status.
-   [ ] Management authority and enrollment metadata.
-   [ ] Entra Connect/Cloud Sync indicators visible to endpoint (not
    secrets).
-   [ ] Microsoft 365 Apps management state.
-   [ ] Conditional Access-related device state indicators, if exposed.
-   [ ] Defender for Endpoint onboarding/health indicators.
-   [ ] Cloud VPN and identity provider client metadata.
-   [ ] Enterprise SSO and authentication broker configuration metadata.

Assess:

-   Device not managed or not compliant.
-   Hybrid join inconsistencies.
-   Stale management enrollment.
-   Security agent or compliance reporting gaps.
-   Difference between on-premises and cloud device identity.

Do not extract access tokens, refresh tokens, PRTs, application secrets
or cloud credentials. Do not query tenant-wide data without separate
authorization.

## 4.26 Virtualization, containers and developer environments

Collect:

-   [ ] Hyper-V feature and service state.
-   [ ] WSL version and distribution inventory, if permitted.
-   [ ] Docker/container runtime presence and version.
-   [ ] Local virtual machine inventory metadata.
-   [ ] Virtual network adapter metadata.
-   [ ] Development runtime versions.
-   [ ] Local Kubernetes or orchestration tooling presence.
-   [ ] Local database services.
-   [ ] Package manager and package inventory metadata.

Assess:

-   Unmanaged virtual machines or containers.
-   Exposed development services.
-   Unsupported runtimes.
-   Unapproved virtualization or container tooling.
-   Potential conflict with endpoint security controls.

Do not inspect container secrets, VM disks or unrelated development
data.

------------------------------------------------------------------------

# 5. AD environment information observable from the workstation

These are discovery objectives, not a claim that every item is available
from a standard user session.

## 5.1 Directory structure and identity inventory

Where authorized and accessible, record:

-   [ ] Forest and domain names.
-   [ ] Domain functional level and forest functional level.
-   [ ] Domain controllers and Global Catalogs.
-   [ ] Sites and subnet mappings.
-   [ ] Organizational Units.
-   [ ] GPO names, links and status.
-   [ ] User and computer object inventory.
-   [ ] Security group inventory and nesting.
-   [ ] Privileged groups and membership.
-   [ ] Service accounts and managed service account presence.
-   [ ] SPN inventory metadata.
-   [ ] Disabled, stale or inactive account indicators.
-   [ ] Account expiration and password-age metadata where permitted.
-   [ ] Trust relationships and trust direction/type.
-   [ ] Domain password and lockout policies.
-   [ ] Fine-Grained Password Policy assignments.
-   [ ] Delegation configuration indicators.
-   [ ] Protected Users and privileged-account protections.
-   [ ] LAPS deployment and policy indicators.

## 5.2 AD security configuration review objectives

Assess, with suitable authorized directory access:

-   [ ] Excessive privileged group membership.
-   [ ] Nested group paths granting unexpected privileges.
-   [ ] Dangerous directory object permissions/ACLs.
-   [ ] Unprotected privileged accounts.
-   [ ] Stale computer and user accounts.
-   [ ] Service account governance and password management.
-   [ ] Kerberos encryption policy and legacy dependencies.
-   [ ] Delegation configuration and business justification.
-   [ ] Domain and forest trust security.
-   [ ] GPO permissions, links and security filtering.
-   [ ] GPOs with risky settings or weak change control.
-   [ ] Domain controller hardening and patch status.
-   [ ] LDAP signing and channel binding enforcement.
-   [ ] SMB signing and legacy protocol exposure.
-   [ ] NTLM usage and restriction policy.
-   [ ] Replication security and privileged replication rights.
-   [ ] Audit policy and monitoring coverage.
-   [ ] AD backup and recovery controls.
-   [ ] Time synchronization hierarchy.
-   [ ] Tiering and administrative workstation model.
-   [ ] Privileged access workstation (PAW) controls.
-   [ ] Windows LAPS / legacy LAPS deployment and access control.

**Do not perform DCSync, credential extraction, ticket attacks, relay,
coercion or privilege escalation as part of this checklist.** Those are
distinct controlled tests requiring explicit written authorization,
dedicated test identities, scope, monitoring coordination and stop
conditions.

## 5.3 Active Directory Certificate Services (AD CS)

Where the environment uses AD CS and the engagement explicitly includes
it, request or review:

-   [ ] Enterprise CA inventory and ownership.
-   [ ] CA server OS and patch baseline.
-   [ ] CA role and service configuration.
-   [ ] Published certificate templates.
-   [ ] Template permissions and enrollment rights.
-   [ ] Template subject/SAN supply settings.
-   [ ] EKUs and application policies.
-   [ ] Manager approval and authorized-signature requirements.
-   [ ] Enrollment agent restrictions.
-   [ ] CA-level security settings.
-   [ ] Web enrollment and enrollment endpoint exposure.
-   [ ] HTTP/HTTPS configuration and authentication.
-   [ ] Certificate mapping and strong-binding policy.
-   [ ] Revocation publication and availability.
-   [ ] CA backup, auditing and key protection.
-   [ ] CA administration group membership.

Do not request certificates, export private keys or attempt
certificate-based privilege escalation without a separate approved test
plan.

## 5.4 Hybrid identity and Microsoft Entra ID

Where applicable, request authorized access to review:

-   [ ] Entra Connect / Cloud Sync architecture.
-   [ ] Sync scope and filtering.
-   [ ] Sync service account privileges.
-   [ ] Password Hash Synchronization / Pass-through Authentication /
    federation configuration.
-   [ ] Seamless SSO configuration.
-   [ ] Conditional Access policies.
-   [ ] MFA and authentication strength policies.
-   [ ] Privileged Identity Management.
-   [ ] Emergency access accounts.
-   [ ] Device join and compliance policies.
-   [ ] Enterprise applications and service principals.
-   [ ] Legacy authentication restrictions.
-   [ ] Sign-in and audit log retention.
-   [ ] Identity Protection and risk policies.

Do not retrieve sync credentials, federation secrets, tokens or
application secrets.

------------------------------------------------------------------------

# 6. Controlled validation tests

These tests are not automatically included in baseline collection. Each
requires explicit scope approval and a documented test plan.

  --------------------------------------------------------------------------
  Test area               Safe validation objective Required condition
  ----------------------- ------------------------- ------------------------
  Domain secure channel   Confirm workstation's     Read-only check approved
                          secure channel is healthy 

  GPO application         Confirm expected policies Read-only check approved
                          are applied               

  DNS/DC discovery        Confirm approved domain   Limited query approved
                          services resolve          

  Firewall                Compare effective rules   Read-only review
                          with baseline             

  SMB                     Verify protocol/signing   Local config review;
                          configuration             active negotiation only
                                                    if approved

  RDP/WinRM/SSH           Confirm service exposure  Local review; remote
                          and policy                check separately
                                                    approved

  LDAP security           Verify                    Domain-side evidence or
                          signing/channel-binding   approved test
                          policy                    

  Kerberos                Review encryption and     No ticket extraction or
                          policy configuration      password attacks

  NTLM                    Review policy and audit   No relay or credential
                          evidence                  interception

  AD CS                   Review template and CA    Separate AD CS
                          configuration             authorization

  Privilege boundaries    Review local group,       No exploit or privilege
                          rights and ACL            escalation
                          configuration             

  EDR                     Confirm sensor health and Vendor/client-approved
                          event reporting           validation only

  Logging                 Confirm expected event    No log tampering or
                          categories and forwarding alert suppression

  Patch posture           Compare installed         Approved vulnerability
                          build/software to current data source
                          approved baseline         

  Network segmentation    Validate only named,      Explicit
                          approved paths            source/destination and
                                                    rate limits

  Authentication controls Verify MFA and access     Client-provided test
                          policy through approved   accounts and limits
                          test accounts             
  --------------------------------------------------------------------------

For each validation record: objective, authorization reference, target,
source endpoint, exact time window, method, expected result, observed
result, impact, evidence, cleanup (if any), and client notification.

------------------------------------------------------------------------

# 7. Information that must not be collected in the general evidence package

Unless a separate, explicit, tightly controlled credential-handling
procedure authorizes a specific item, do not collect:

-   Passwords or password hashes.
-   LSASS memory or process dumps.
-   SAM, SECURITY or SYSTEM hives for credential extraction.
-   Kerberos tickets or ticket caches.
-   NTLM challenge-response captures.
-   Browser cookies, session identifiers or saved passwords.
-   PRTs, OAuth tokens, refresh tokens or API keys.
-   Private keys, PFX files or BitLocker recovery keys.
-   VPN secrets or Wi-Fi pre-shared keys.
-   Email contents, personal documents or user browsing history.
-   Unrelated user profile contents.
-   Full contents of network shares.
-   Personal or regulated data not required for the assessment.

If a secret is encountered accidentally: stop collection of that item,
do not reproduce it in the report, restrict access to the evidence,
notify the designated client contact according to the engagement
procedure, and document the incident without copying the secret.

------------------------------------------------------------------------

# 8. Evidence collection and integrity

## 8.1 Evidence metadata

Every artifact must have:

-   Assessment ID.
-   Evidence ID.
-   Hostname and asset ID.
-   Collection date/time with time zone.
-   Collector identity.
-   Collection tool and version.
-   Command/query or collection method.
-   Execution context (standard user/elevated).
-   Source category.
-   Original file name and path.
-   SHA-256 hash.
-   Sensitivity classification.
-   Redaction status.
-   Notes and limitations.

## 8.2 Evidence handling rules

-   Store evidence only in the client-approved location.
-   Encrypt evidence at rest and in transit.
-   Restrict access to named assessment personnel.
-   Keep raw evidence separate from analyst notes and report-ready
    extracts.
-   Redact secrets, personal data and unrelated identifiers.
-   Do not place secrets in filenames, console output, AI prompts or
    GitHub.
-   Maintain an evidence manifest and chain-of-custody record.
-   Hash files after collection and again before transfer.
-   Follow the client's retention and secure-deletion requirements.
-   Never upload client evidence to public repositories or public AI
    services.

## 8.3 Suggested evidence structure

``` text
<Assessment-ID>/
├── 00-Engagement-and-Scope/
│   ├── Authorization-Reference.txt
│   ├── Scope-and-Exclusions.txt
│   └── Collection-Plan.md
├── 01-Asset-and-OS/
├── 02-Domain-and-Identity/
├── 03-Network-and-DNS/
├── 04-Group-Policy/
├── 05-Users-Groups-and-Rights/
├── 06-Services-Drivers-and-Tasks/
├── 07-Endpoint-Protection/
├── 08-Authentication-and-Credential-Protection/
├── 09-Firewall-SMB-and-Remote-Access/
├── 10-Certificates-and-Cryptography/
├── 11-Logging-and-Monitoring/
├── 12-Software-and-Patching/
├── 13-Storage-and-Device-Control/
├── 14-Cloud-and-Hybrid-Identity/
├── 15-Approved-Validation/
├── 16-Analyst-Notes/
└── 17-Evidence-Manifest/
```

------------------------------------------------------------------------

# 9. Findings methodology

For each finding, capture:

1.  Finding ID and title.
2.  Affected asset(s).
3.  Severity and CVSS version/vector where applicable.
4.  CWE and relevant Microsoft/CIS benchmark reference.
5.  Description.
6.  Security impact and realistic threat scenario.
7.  Evidence and reproducible observation.
8.  Preconditions and privileges required.
9.  Scope and exposure.
10. Root cause.
11. Remediation recommendation.
12. Compensating controls.
13. Validation/retest method.
14. Limitations and false-positive considerations.
15. Client owner and target remediation date, if supplied.

Use the client's approved severity model. Do not assign a critical
rating solely because a setting is non-compliant; consider
exploitability, exposure, privilege required, business impact and
compensating controls.

------------------------------------------------------------------------

# 10. Final deliverables

The AI skill should produce:

-   [ ] Executive summary.
-   [ ] Scope, assumptions and exclusions.
-   [ ] Asset and endpoint profile.
-   [ ] Domain relationship and identity context.
-   [ ] Network and DNS configuration summary.
-   [ ] Effective GPO summary.
-   [ ] Local user/group and privilege review.
-   [ ] Endpoint security posture.
-   [ ] Authentication and credential-protection posture.
-   [ ] Services, scheduled tasks and application inventory.
-   [ ] Firewall, SMB and remote-access review.
-   [ ] Certificates and cryptographic posture.
-   [ ] Logging and monitoring coverage.
-   [ ] Patch and software risk summary.
-   [ ] AD/AD CS/hybrid identity visibility and access gaps.
-   [ ] Controlled validation results.
-   [ ] Findings with evidence and remediation.
-   [ ] Unverified items and additional access required.
-   [ ] Evidence manifest and collection limitations.

------------------------------------------------------------------------

# 11. AI skill behavior and operating instructions

The AI assistant using this playbook must:

1.  Begin by checking authorization, scope, exclusions and safety
    constraints.
2.  Ask for missing engagement-critical details; do not invent them.
3.  Separate endpoint-local checks from domain-wide checks.
4.  Mark each item as `PASS`, `FAIL`, `REVIEW`, `NOT_APPLICABLE`,
    `NOT_ACCESSIBLE` or `NOT_TESTED`.
5.  Record the evidence supporting every conclusion.
6.  Distinguish observed facts from assumptions and inferences.
7.  Prefer built-in Windows facilities and approved client tools.
8.  Use read-only queries by default.
9.  Explain whether a check needs standard-user or administrator rights.
10. Never elevate privileges or bypass execution restrictions.
11. Never disable or evade security controls.
12. Never extract credentials, secrets, private keys or personal data.
13. Never run destructive, disruptive, persistence or lateral-movement
    actions.
14. Never expand the target scope based on discovered systems.
15. Identify active tests and obtain explicit approval before them.
16. Provide one step at a time when the operator requests interactive
    execution.
17. Before providing a command, explain its purpose, privilege
    requirement, expected output and whether it changes system state.
18. Include error handling and record unavailable checks rather than
    silently skipping them.
19. Redact sensitive values before creating summaries or AI context.
20. Generate a final coverage matrix showing completed, failed,
    inaccessible and untested checks.

### Required status definitions

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  PASS                                The check was performed and met the
                                      documented baseline

  FAIL                                The check was performed and did not
                                      meet the documented baseline

  REVIEW                              A human must interpret the result
                                      or confirm business justification

  NOT_APPLICABLE                      The control does not apply to this
                                      endpoint/environment

  NOT_ACCESSIBLE                      The required data or permission was
                                      unavailable

  NOT_TESTED                          The check was intentionally not
                                      performed
  -----------------------------------------------------------------------

### Required per-check record

``` yaml
check_id: WIN-IDENTITY-001
category: Domain and identity
check_name: Domain membership state
status: PASS
risk: Informational
target: CLIENT-WORKSTATION
execution_context: Standard user
activity_class: READ_ONLY
method: Approved Windows system query
observed_result: "Domain joined"
expected_result: "Endpoint is joined to the approved client domain"
evidence:
  - "02-Domain-and-Identity/domain-membership.txt"
timestamp: "YYYY-MM-DDThh:mm:ss+TZ"
limitations: []
recommendation: null
```

------------------------------------------------------------------------

# 12. Coverage matrix

Use this as the top-level completeness tracker.

  -----------------------------------------------------------------------
  ID                      Assessment domain       Required coverage
  ----------------------- ----------------------- -----------------------
  01                      Authorization and scope Approval, ROE,
                                                  exclusions, stop
                                                  conditions

  02                      Hardware and asset      Host, hardware,
                          identity                firmware, TPM

  03                      Windows OS              Edition, build,
                                                  lifecycle, updates

  04                      Domain membership       Domain, forest context,
                                                  DC, secure channel

  05                      User identity           Current user, SID, UPN,
                                                  logon context

  06                      Groups and rights       Local/domain groups,
                                                  user rights, admin
                                                  status

  07                      Network                 NICs, IPs, routes,
                                                  connections, listeners

  08                      DNS                     Resolver, suffix, DC
                                                  locator, SRV records

  09                      Group Policy            Effective user/computer
                                                  policies and failures

  10                      Endpoint protection     Defender, EDR, ASR,
                                                  SmartScreen

  11                      Credential protection   Credential Guard, LSA,
                                                  NTLM, Kerberos policy

  12                      Local security          UAC, security options,
                                                  security baseline

  13                      Services and drivers    Service accounts,
                                                  binaries, drivers,
                                                  permissions

  14                      Tasks and startup       Scheduled tasks,
                                                  autoruns, scripts

  15                      Filesystem and registry ACLs, writable paths,
                                                  configuration exposure

  16                      Software inventory      Applications, runtimes,
                                                  versions, EOL

  17                      Firewall                Profiles, rules,
                                                  listeners, logging

  18                      SMB and shares          Protocols, signing,
                                                  shares, permissions

  19                      Remote access           RDP, WinRM, SSH, remote
                                                  support

  20                      PKI and certificates    Stores, trust, EKU,
                                                  auto-enrollment
                                                  metadata

  21                      TLS and cryptography    Schannel, protocols,
                                                  cipher policy

  22                      PowerShell and          Logging, language mode,
                          application control     AppLocker, WDAC

  23                      Event logs and          Audit policy,
                          monitoring              retention, forwarding,
                                                  EDR

  24                      Browser and             Versions, policies,
                          productivity            extensions, macros

  25                      Removable media and DLP USB policy, encryption,
                                                  DLP health

  26                      Backup and recovery     Backup agents, recovery
                                                  configuration

  27                      Cloud and hybrid        Entra, Intune, device
                          identity                compliance

  28                      Virtualization and      Hyper-V, WSL, Docker,
                          containers              local VMs

  29                      AD directory review     Users, groups, OUs,
                                                  GPOs, trusts,
                                                  delegation

  30                      AD CS                   CAs, templates,
                                                  enrollment and CA
                                                  security

  31                      Domain controller       DC hardening, patching,
                          review                  audit and services

  32                      Controlled validation   Only explicitly
                                                  approved active tests

  33                      Evidence management     Hashes, chain of
                                                  custody, redaction

  34                      Reporting and retest    Findings, remediation,
                                                  coverage and
                                                  limitations
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 13. What this playbook does not claim

No checklist can guarantee that every possible vulnerability has been
found. Results depend on:

-   Windows version and edition.
-   Whether the operator has standard-user or administrator rights.
-   Domain permissions and directory visibility.
-   Network connectivity and VPN state.
-   GPO processing and management tooling.
-   EDR restrictions and client policy.
-   Client-provided scope and exclusions.
-   Whether domain controllers, AD CS, Entra ID and management consoles
    are separately in scope.

A complete AD security assessment requires separate, authorized review
of domain controllers, directory permissions, trusts, GPOs, AD CS,
identity synchronization, privileged access, monitoring and recovery
controls.

**Completion criterion:** The assessment is complete only when every
applicable row in the coverage matrix has a recorded status, evidence
reference or documented reason why it could not or should not be tested.
