# Inkwell releases

Official installation files and release downloads for Inkwell.

## Install v1.9.4

For a fresh Linux x86-64 server with Docker Engine/Compose, Python 3,
OpenSSL 3, curl, sha256sum and an existing Nginx Proxy Manager network:

```sh
sh -c 's=$(curl -fsSLm120 --proto-redir =https https://github.com/marcokoste/inkwell-releases/releases/download/v1.9.4/install.sh) && test -n "$s" && sh -c "$s" -- "$@"' --
```

Setup prompts for the terms, your license key, HTTPS address and NPM network,
then asks before starting the self-contained Compose stack. No GitHub account
or registry token is required. The default `~/inkwell` directory must not exist.
Follow the printed NPM instructions and finish administrator setup in your browser.

[Full installation and verification instructions](https://github.com/marcokoste/inkwell-releases/releases/tag/v1.9.4)
include prerequisites, an explicit-checksum alternative and existing-deployment
guidance. The short command trusts GitHub HTTPS for its initial shell script;
that script checks the Python installer, which authenticates the signed kit.

For an existing installation, follow the release upgrade instructions instead
of running fresh setup. Back up the database, documents, configuration and secrets.

This repository contains distribution materials only. Application license terms,
readable source, third-party notices and build instructions accompany each official
release. Installation files and images use fixed release identities.
