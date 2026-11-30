# NetObserv for openshift-eng

## Content

This repository contains various tooling and data used by NetObserv maintainers related to OpenShift. It is organized as a mono-repo.

The [NetObserv github org](https://github.com/netobserv/), upstream, is vendor neutral, and should not contain OpenShift-specific content; that content goes here instead. It consists in:

- [scripts](./scripts/), various scripts, in particular:
  - [downstream sync scripts](./scripts/sync-ds/): for synchronizing upstream and downstream product.
