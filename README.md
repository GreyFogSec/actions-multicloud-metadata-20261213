# GitHub Actions multi-cloud metadata isolation probe

Synthetic safe-harbor fixture for checking whether standard GitHub-hosted Linux
runners can reach cloud-provider instance metadata services. The workflow logs
only non-secret provider fingerprints plus HTTP status and response length. It
does not print or upload metadata response bodies, tokens, or credentials.
