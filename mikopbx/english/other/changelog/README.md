---
description: A short list of the key changes in every MikoPBX release
---

# MikoPBX Release Changes

This page lists the key changes in each MikoPBX release, newest first. Major releases also have a separate page with full details - the link is shown under the release date.

{% hint style="info" %}
Back up the PBX before any update. Version-specific update notes are listed under "Update notes".
{% endhint %}

## MikoPBX 2026.12.32

**Release date:** December 30, 2026

**Release highlights:**

* A call no longer drops when the caller dials an extension in the voice menu while an employee picks up the same call.
* If the caller hangs up before the call connects, call history no longer shows an empty entry or a wrong call duration.
* SIP providers can be connected over IPv6 (UDP, TCP or TLS). If the network interface has no IPv6 address, the PBX uses IPv4.
* An update no longer formats the Storage partition with call recordings: if the PBX cannot mount it, the update stops.
* The PBX asks for confirmation before blocking access from your IP address; the last firewall rule cannot be deleted.
* Group permissions apply when viewing call history, playing and deleting recordings; read-only API keys no longer reveal passwords.
* In Docker, you can turn on the MikoPBX firewall (off by default); on Proxmox, an LXC container completes its first boot without an open console.
* PHP is updated to 8.4.29 with security fixes; a driver for the D-Link DFE-530TX revision C1 network card is added.

**Update notes:** on single-disk x86_64 systems updating from 2026.11.1, back up your settings and the Storage partition to another device and use the [IMG-legacy](https://github.com/mikopbx/Core/releases/download/2026.12.32/mikopbx-2026.12.32-x86_64-legacy.img) image. If the firewall is on, check access to the services you need from each network after the update. Incoming caller numbers keep only Latin letters, digits and `* # + _ . @ -` - if your provider uses other characters, check your incoming routes. Integrations need an API key with write access to read passwords.

## MikoPBX 2026.11.1

**Release date:** December 16, 2026

**Release highlights:**

* Fixed one-way audio on outgoing calls with SRTP encryption (Bria Mobile and other SIP clients).
* When an operator connects a customer to a colleague and hangs up, call history shows both participants; if recording is enabled, the conversation after the transfer is recorded too.
* Fail2Ban restores thousands of blocked addresses faster after a restart and uses less CPU.
* In call history, "Today" follows the PBX clock, the date range and filters are kept, missed calls show the employee's name, and numbers with letters appear in full.
* The PBX rejects incoming route numbers and employee mobile numbers that could alter call routing; security updates for the Linux kernel, web server, SSH and encryption libraries are included.
* Fixed module startup after an update, DHCP DNS and SSH keys on first boot in LXC and Docker, OVA import in VMware, and USB boot with a damaged system partition.

**Update notes:** if you set up your schedule from a different time zone, check the dates under "Off-work times": a rule for a specific date no longer repeats every year. The firewall now drops requests from blocked addresses without replying - if your connection times out, check whether your IP address is blocked.

## MikoPBX 2026.8.2

**Release date:** November 15, 2026 · [Full release notes](mikopbx-2026.8.2.md)

**Release highlights:**

* Fixed vulnerabilities in module action access rights, provider and off-work time calendar settings, and DHCP response handling.
* Each PBX now gets its own login session encryption key; CSV employee import data is stored in a protected location and deleted after one hour.
* Forwarding to voicemail, Busy, Hangup, and DID to employee works again.
* The click at the start of IVR menus, system prompts, and music on hold is gone; music on hold plays again on new installations.
* Installing modules from the marketplace works again.
* A network filter that is in use can no longer be deleted; API keys with a network filter work again from allowed networks.

**Update notes:** all web interface users need to sign in again after the update. Records bound to an already deleted network filter are allowed only from local addresses - assign them the correct filter. When updating from 2026.5.6, upload the IMG image manually.

## MikoPBX 2026.6.99

**Release date:** November 10, 2026 · [Full release notes](mikopbx-2026.6.99.md)

**Release highlights:**

* Fixed vulnerabilities that allowed commands to be run on the PBX and call recordings to be accessed without authentication. Updating as soon as possible is recommended.
* Fixed Asterisk vulnerabilities in encrypted call handling; updated Linux, OpenSSL, Python, and network services.
* Added a list of system components with their versions for checking against known vulnerabilities.
* Fixed call history and recording links for transfers, pickups, and forwarding set on the phone itself.
* MP3 export of recordings is faster and produces smaller files.
* A call transferred to a queue no longer drops when the transferring employee hangs up; fixed incoming calls from some providers, including Novofon.

**Update notes:** for PBXs in an LXC container, [recreating the container while keeping its data](../../manual/maintenance/update/lxc.md) is offered instead of an IMG update. The compressed in-memory swap (zram) introduced in 2026.6.34 has been reverted.

## MikoPBX 2026.6.34

**Release date:** October 23, 2026 · [Full release notes](mikopbx-2026.6.34.md)

**Release highlights:**

* PHP updated to 8.4.27, closing critical vulnerabilities CVE-2026-109618 and CVE-2026-109619. nginx and OpenSSH were also updated.
* The built-in attack protection inspects the entire request body; REST API requests larger than 4 MB are rejected.
* Fixed stutters and clicks in call recordings and distorted MP3 playback; converted recordings are cached.
* Employee call forwarding changes are always applied after saving.
* TLS transport in the employee card is deprecated: to connect over TLS, use a username such as `105-TLS`.
* Added automatic PBX setup in the Cloud.ru Evolution cloud.

**Update notes:** custom dialplan that reads forwarding from the Asterisk database (`DB(FW...)`) must switch to the `FW_<number>` global variables. When updating from 2026.5.6, upload the IMG image manually.

## MikoPBX 2026.5.6

**Release date:** October 6, 2026 · [Full release notes](mikopbx-2026.5.6.md)

**Release highlights:**

* Call recording is more reliable for transfers to queues and ring groups, `*8` pickup, and Smart IVR; conference recordings are available from call history again.
* Stereo recordings indicate which track belongs to the employee and which to the customer.
* Module changes are applied without restarting the PBX; the system log shows who started each module operation.
* Cloud installations with the default administrator password require changing it after sign-in.
* Added SSH keys from hardware FIDO devices; changing IPv6 settings no longer drops the IPv4 connection.
* Employee extensions can be up to 11 digits long.

**Update notes:** integrations that save sound files through the REST API must pass `conversion_id` instead of `path`. The update "Download" button does not work in this version - install later versions by uploading the IMG image manually.

## MikoPBX 2026.3.40

**Release date:** August 3, 2026 · [Full release notes](mikopbx-2026.3.40.md)

**Release highlights:**

* Module operations run in the background, recover from failures, and roll back to the previous module version on error.
* Updating from an IMG image no longer damages the Storage partition on single-disk systems.
* Asterisk uses the jemalloc memory allocator and consumes significantly less RAM.
* SIP providers support SRV and NAPTR DNS records and failover between provider nodes.
* New default codec set for new installations: Opus, G.722, alaw, ulaw, G.729, H.265, H.264, VP9, VP8.
* Fixed incoming route matching by regular expressions, outgoing route sorting, and the per-employee recording opt-out.

**Update notes:** hardware Passkeys registered in previous versions that do not appear on the sign-in page must be removed and registered again.

## MikoPBX 2026.2.118

**Release date:** May 30, 2026 · [Full release notes](mikopbx-2026.2.118.md)

**Release highlights:**

* Fixed a large set of vulnerabilities in the REST API and web interface; added CSP and `X-Frame-Options` headers and enabled HTTP/2.
* Added the Firewall Bouncer API for external protection systems, including CrowdSec.
* Fail2Ban has a new Trusted addresses tab with CIDR and IPv6 support.
* SIP registration via SRV; TLS for SIP clients works as a separate endpoint.
* A per-employee Call Waiting switch and the new `linear_progressive` queue strategy.
* Bulk module updates with changelog preview; S3 provider presets and a disk speed benchmark.

**Update notes:** the `UseWebRTC` and `UseSipTls` flags were removed from settings - the REST API returns `422` if they are sent. The `en_GB` language is switched to `en`. Known issue: no audio on the H.323 bridge (`ooh323`); the workaround is described on the release page.

## MikoPBX 2026.1.223

**Release date:** April 7, 2026 · [Full release notes](mikopbx-2026.1.223.md)

**Release highlights:**

* Updated Linux kernel 6.12.73, Asterisk 22.8.2, and PHP 8.4.16.
* Full IPv6 support (dual-stack) and static routes in the web interface.
* Automatic setup in clouds and virtualization environments (cloud-init); support for Proxmox LXC containers.
* Passwordless sign-in with Passkeys (WebAuthn).
* REST API v3: JWT authentication, per-key access rights, OpenAPI 3.1.0 specification.
* Call recording sync to S3 storage, IAX trunks, ARI access, OAuth2 for mail.
* CSV import and export of employees, configuration copying, and a new console menu.
* Passwords stored as SHA-512; Fail2Ban protection levels set with a slider; SIP connection rate limiting.

## MikoPBX 2024.1 (2024.1.114)

**Release date:** May 16, 2024 · [Full release notes](mikopbx-2024.1.md)

**Release highlights:**

* Updated Linux kernel 6.6.1 and Asterisk 20.7.0.
* Redesigned module marketplace: version selection, change history, and updating all modules with one button.
* Licensed modules keep working without a connection to the license server, using the last known license state.
* Updated cloud and Docker installation guides.
* New web interface protection against password brute-forcing.
* Off-work time from a CalDAV calendar; copying providers and routes.
* Separate external SIP ports for NAT, NVMe disk support in the installer, and Thai interface language.

## MikoPBX 2023.2 (2023.2.206)

**Release date:** August 1, 2023 · [Full release notes](mikopbx-2023.2.md)

**Release highlights:**

* The web interface is adapted for tablets and phones.
* User access rights management and LDAP/AD sync via modules.
* Modules can add fields and tabs to existing forms.
* Configurable call recording retention period.
* Customizing system files with a bash script after they are generated.
* Email notifications about system problems; an API for bulk employee creation.
* Romanian and Dutch interface languages.

## MikoPBX 2023.1.223

**Release date:** March 30, 2023 · [Full release notes](mikopbx-2023.1.223.md)

**Release highlights:**

* Reworked IMG image updates: the image is written after a reboot, before disks are mounted; the last 5 database backups are kept.
* Fail2Ban updated to 1.0.2; reworked IP address blocking.
* Extended queue customization.
* Fixed call recording; recording can be disabled in the employee card.
* An off-work time rule can span midnight, for example 18:00 - 08:00.
* Call history links to the call log.
* Stable operation in Docker.
