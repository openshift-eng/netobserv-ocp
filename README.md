# NetObserv for openshift-eng

## Content

This repository contains various tooling and data used by NetObserv maintainers related to OpenShift. It is organized as a mono-repo.

The [NetObserv github org](https://github.com/netobserv/), upstream, is vendor neutral, and should not contain OpenShift-specific content; that content goes here instead. It consists in:

- [docs](./docs/): various documentation.
- [catalogs](./catalogs/): OLM FBC catalog generation for OpenShift.
- [release-notes](./release-notes/): archived downstream release notes.
- [scripts](./scripts/), various scripts, in particular:
  - [downstream sync scripts](./scripts/sync-ds/): for synchronizing upstream and downstream product.
  - [TLS scanner](./scripts/tls-scanner/): TLS endpoints inspection.
- [must-gather](./must-gather/): extension to collect NetObserv related data with OpenShift must-gather.

## Konflux / Tekton

This repository is onboarded with Konflux / Tekton for the catalog fragments definitions. See also: [Konflux.md](./docs/Konflux.md).
