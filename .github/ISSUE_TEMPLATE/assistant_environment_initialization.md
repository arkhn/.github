---
name: Assistant environment initialization
about: Checklist to deploy a new Arkhn Assistant environment for a client
title: "[CLIENT] Assistant deployment"
labels: "type/feature, assistant"
---

<!-- Replace CLIENT in the title with the client's short name, e.g. [Cort37] -->

<!-- One sentence on the pilot: client, service, kick-off date + link to the launch slides -->

## Planning

<!-- Dates agreed with the client at kick-off -->
- environment deployed:
- VPN up:
- data connection (Harvester):
- first users (référents):

## Deployment context

- Pré-requis techniques / Q&A technique: <!-- link to the client's doc, filled during the technical workshop -->
- CR of the technical workshop: <!-- link -->
- Hospital software (DPI) and other sources: <!-- e.g. ARIA (SQL + SMB share), Hopital Web (MariaDB), Easily, HM (Oracle)... -->
- Client technical contact: <!-- name, email -->
- Slack channel: <!-- #proj--client--assistant -->

**Standalone ?**

- [ ] New standalone environment
- [ ] Assistant added on top of the existing EDS stack

**Hosting ?**

- [ ] Cloud AZNetwork (application) + Scaleway (GPU inference) — site-to-site IPsec VPN
- [ ] On-premise

## Documentation

- [ ] QA technique / pré-requis techniques validated with the client
- [ ] create the network matrix from the [template](https://docs.google.com/spreadsheets/d/1alDJeLtSJYfj5BgJ16rupT2A3ho0JEA2MJbd2XBu2oU/edit?gid=0#gid=0)
- [ ] record the new environment in the [env summary](https://docs.google.com/spreadsheets/d/1F_vPzAkQai56mJirW4nuIr4HnAOnrGgGtypJUDHQiHs/edit?gid=0#gid=0)
- [ ] create the ["How to connect" page](https://www.notion.so/arkhn/Hospital-access-How-to-connect-to-cde891dea219407f90182dd1a7373c90?source=copy_link)

## Client pre-requisites

<!-- What the client must provide. Owner on Arkhn side: project manager, with DevOps for technical details -->

- [ ] Network matrix sent to the client and validated
- [ ] VPN parameters exchanged (peer, PSK, local networks) <!-- note opening hours if the VPN is restricted -->
- [ ] Public IP(s) of the hospital — one is enough at pilot stage
- [ ] DNS entry created: <!-- e.g. arkhn.client.fr -->
- [ ] TLS certificate — signed by the hospital, delivered by mail or secure link. **Create the CSR on the VM and send it**, and ask for the full chain (intermediate and root CA), not just the leaf ([Certificats TLS](https://app.notion.com/p/2b2403a7adf380cea44de56656f09971)). If Let's Encrypt: ask for a DNS token limited to the `_acme-challenge` record
- [ ] LDAP / AD — ask for the server address (LDAPS), a read-only bind account, the base DN, the group name if access is restricted ([SSO Configuration through LDAP](https://app.notion.com/p/373403a7adf3802d93d0d2d82e805e34)), plus a test account (or a clinical sponsor who tests for us)
- [ ] Read-only account on each data source: <!-- list them; replica or production? -->
- [ ] (On-premise only) Outbound flows opened from the hospital to Arkhn services: Nexus, LiteLLM, Langfuse (HTTPS 443)

## Deployment

### Machine preparation

<!-- Cloud AZNetwork -->
- [ ] Check there is enough capacity (RAM) on the Proxmox hypervisor
- [ ] [Create the machine in AZNetwork](https://app.notion.com/p/arkhn/Cr-ation-de-VM-AZNetwork-Proxmox-318403a7adf380f49d63d4c0f39add56?source=copy_link)
   - Debian 12
   - 32 GB RAM
   - 8 cores
   - 500 GB disk, / = 100 GB, /home = 100 GB, /var = the rest. Double once the project gets mature.
- [ ] Ask AZNetwork sysadmins to create a new network for the env and provide the associated VLAN tag
- [ ] Ask AZNetwork to allow users to access ports 80 and 443
- [ ] Share the machine IPs with the client (network matrix, DNS, VPN)

<!-- On-premise / on top of the EDS stack: delete the block above, then follow the Initial setup (v2), Platform mode -->

### Install

- [ ] Set the SSH public key in the target machines
- [ ] Create a dedicated Nexus account for the env, and check ArgoCD can read Nexus `arkhn-releases`
- [ ] Prepare the `deployment-*` repo from [deployment-template-assistant](https://github.com/arkhn/deployment-template-assistant) and replace the `REPLACE_ME` placeholders
- [ ] [Install Arkhn CLI](https://www.notion.so/arkhn/Installation-procedure-ea3aa3e34c7845bea611a80445c77b85?source=copy_link)
- [ ] Follow the [Initial setup](https://app.notion.com/p/3a7403a7adf380598b7df72f8600948d): deploy Neogeo (k3s, ArgoCD), then sync Assistant in ArgoCD
- [ ] Record passwords in bitwarden:
    - Machine
    - ArgoCD
    - Nexus
    - Grafana
    - Vault token
    - Data source accounts, AD bind account
- [ ] Configure a VPN tunnel
- [ ] Configure TLS
- [ ] Configure LDAP (check the AD is reachable from the machine)
- [ ] Configure Authelia
- [ ] Configure the connections between Assistant (Harvester) and the hospital software

### Config checklist

- [ ] Dedicated DNS for Assistant working from a hospital workstation, with a valid certificate (no browser warning)
- [ ] LiteLLM dedicated virtual key set up, call on the chat working
- [ ] Traces received in Langfuse
- [ ] One user managed to log in with Authelia (AD account)
- [ ] Harvester reaches the data source(s)

## Related issues

<!-- Harvester EPIC for the data connection, e.g. [Harvester] <DPI> connection -->
