# Upgrading VA to version 2.20.0

This document covers the steps needed when upgrading from appliance 2.19.0 to
2.20.0; if you are upgrading from a lower version work through the
[previous documentation for upgrading to 2.19.0](upgrading2-2.19.0.md) first.
Read the official
[Helm upgrade notes](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-helm/upgrading#to-2200)
alongside this document; what follows is the appliance-specific version of it.

Compared to the 2.19.0 upgrade this one is uneventful - nothing has to run
before the upgrade and nothing can lock you out. Two things are good to know
before you start:

| what | comes from | what you see |
|---|---|---|
| core migrates the `discovery_certificate` table while it starts | chart 2.20.0 | the installation sits in `Install` for up to 45 minutes on a large installation - this is normal, do not interrupt it |
| the `certheaderencode` traefik plugin of 2.19.0 is removed | appliance-tools 2.20.0 | traefik restarts once at the end of the installation, the web interface is unreachable for a few seconds |

Core 2.20.0 reads the client certificate header the way traefik writes it,
chain included, so the plugin that rewrote the header on a 2.19.0 appliance is
gone. The upgrade removes it from the cluster on its own, **after** the new
chart is installed; certificate login keeps working throughout, there is
nothing to do.

## 0. Back up first

1. A snapshot of the whole virtual machine, so you can go back.
2. A database dump, see the
   [operations documentation](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/operations#backup).
3. A copy of `/etc/ilm-ansible/vars/` - it holds `keycloak.yml` (the Keycloak
   client secret) and `cbom.yml` (the storage credentials of the CBOM
   repository).
4. A copy of `/home/ilm/` - it holds `values.custom.yaml` and your trusted
   certificates file, both are read again by every run of the installation.
   Together with the directory above this is the
   [minimum backup](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/operations#backup)
   of an appliance.

## 1. Update the Operating System & ilm-appliance-tools

Choose [Update Operating System](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/TUI/main-menu#update-operating-system)
from the advanced menu. This runs `apt update && apt upgrade`, which is how
the new `ilm-appliance-tools` package gets onto the appliance. Log out and
back in to apply the changes, the TUI itself comes from that package.

> **Keep your own configuration.** The files in `/etc/ilm-ansible/vars/` are
> shipped as Debian conffiles, so `apt` asks about every one of them you have
> ever changed. Answer **N**, keep your currently-installed version - it is
> the default, so pressing enter is enough. Taking the maintainer's version
> resets the database credentials, the registry credentials, the network
> settings and the list of installed ILM components to the defaults of a
> fresh appliance.

Verify that the new tools are installed:

```bash
ilm@ilm:~$ ilm-versions
appliance: 2.19.0; tools: 2.20.0; chart: 2.19.0; rke2: v1.36.2+rke2r1
```

> The version in the title bar of the TUI is read from `/etc/appliance_version`
> and does **not** change during an upgrade, and it is perfectly fine for the
> tools to be newer than the appliance, see the
> [versioning documentation](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/operations#versioning).

## 2. Set the version and run the upgrade

Open [Configure ILM](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/TUI/main-menu#configure-ilm)
in the main menu and check that `version` says `2.20.0` - the updated package
ships that as its default, so unless the apt question above was answered with
N (as it should be) set it by hand.

Run [Install only ILM](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/TUI/advanced-menu#install-only-ilm)
in the advanced menu. RKE2 keeps running, only the releases are upgraded; the
CBOM repository, if it is enabled, is raised to 1.2.0 - the version core
2.20.0 requires - in the same run.

> **Patience.** Core migrates its table of discovered certificates while it
> starts, and the installation waits for it. On an appliance with tens of
> thousands of certificates this takes half an hour; the helm timeout of the
> appliance allows 45 minutes. Interrupting the wait does not stop the
> migration, it only hides its outcome.

At the very end of the run the leftovers of the 2.19.0 traefik plugin are
removed and traefik restarts once - a few seconds in which the web interface
does not answer.

## 3. Verify

```bash
ilm@ilm:~$ ilm-versions --detailed
ilm@ilm:~$ ilm-status
```

Log in to the administrator interface - also with your certificate, which now
works without the plugin that 2.19.0 needed for it. In the connector list,
Software Cryptography Provider shows **two** registrations after this
upgrade, the existing v1 and a new v2 - that is intended, keep both.

Several connectors sit in **Waiting for approval** after the upgrade: the
upgrade registered their new interfaces (that is where the v2 entries come
from) and new interfaces need an approval. Approve them in the connector
list; nothing uses the new interfaces until then, the connectors themselves
keep working.

## 4. Optional: the PKCS#11 Cryptography Provider

2.20.0 brings a new connector for keys in hardware security modules
(Utimaco CryptoServer, Securosys Primus, Entrust nShield, and the bundled
SoftHSM for trying it out). It is a private component: configure the
registry credentials under
[Docker Repository](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/TUI/main-menu#configure-docker-repository-access-credentials)
first, then tick `PKCS#11 Cryptography Provider` in
[Configure ILM](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/deployment-appliance/TUI/main-menu#configure-ilm)
and run **Install only ILM** again.

The chart's defaults run only the SoftHSM sidecar; vendor HSMs need the
sidecar image finalized with the vendor's library and their connection
settings, written into `/home/ilm/pkcs11-values.custom.yaml` - see the README
of the ilm role and the chart documentation.

Unlike the connectors of the ilm chart this one is not registered with the
platform automatically. After the installation, register

```
http://pkcs11-cryptography-provider.ilm.svc.cluster.local:8080
```

in the web interface as a Cryptography Provider, on the **v2** tab - or over
the API, which takes the same thing as:

```bash
curl --cert admin.pem --key admin.key https://ilm.local/api/v2/connectors \
  -H 'Content-Type: application/json' \
  -d '{"name": "PKCS11-Cryptography-Provider",
       "url": "http://pkcs11-cryptography-provider.ilm.svc.cluster.local:8080",
       "authType": "none", "version": "v2"}'
```

Then create a Token against a configured profile and a test key to confirm it
is operational; `helm test pkcs11-cryptography-provider -n ilm` checks that
every profile reaches its HSM.
