# Security Policy

## Reporting a Vulnerability

`ssh.plus` manages SSH private keys, host configurations, and remote terminal sessions. Do not open public GitHub Issues for security vulnerabilities.

Report security issues privately using one of the following channels:

1. GitHub Private Vulnerability Reporting via the Security tab of `luodaoyi/ssh.plus`.
2. Direct security email to `security@ssh.plus`.

Please include the affected commit SHA or version tag, operating system, reproduction steps, and impact assessment.

## Scope

Security reports in scope include:

* Zero-knowledge E2EE cryptography, KDF parameter validation, `AAD` integrity, and `key_epoch` rotation.
* Private key storage, Windows NTFS DACL creation, Unix `0600` file permissions, and OS credential store gating.
* `~/.ssh/config` `Include` isolation and parser edge cases.
* Terminal escape sequence handling, `OSC 7` hostname verification, `OSC 52` clipboard isolation, and `OSC 7501` text sanitization.
* SFTP local-edit temporary directory isolation, editor invocation, and path traversal checks.
* `Ed25519` auto-updater signature verification and QML `QQmlNetworkAccessManagerFactory` network blocking.

## Response Timeline

* Initial acknowledgement within 48 hours.
* Triage and severity assessment within 5 business days.
* Coordinated public disclosure after a verified fix ships to `Stable` and `Daily` channels.
