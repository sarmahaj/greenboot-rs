# RHEL 9.10 test evidence

Test logs supporting [fedora-iot/greenboot-rs#250](https://github.com/fedora-iot/greenboot-rs/pull/250)
(RHEL 9.10 test support).

All runs from PR HEAD `4b46952`, on a native RHEL 9.10 x86_64 Testing Farm
reserved guest (provisioned from `RHEL-9.10.0-20261129.1`), in compose-RPM mode
against `RHEL-9.10.0-20261209.1` — greenboot `0.16.7-0.el9_9` installed from the
compose.

| Log | Result |
|---|---|
| [`greenboot-bootc-qcow2_rhel-9.10.log`](logs/greenboot-bootc-qcow2_rhel-9.10.log) | PASS — "Totally 22 test passed" (`ok=75 failed=0`) |
| [`greenboot-bootc-anaconda-iso_rhel-9.10.log`](logs/greenboot-bootc-anaconda-iso_rhel-9.10.log) | PASS — "Totally 22 test passed" (`ok=75 failed=0`) |
| [`greenboot-ostree_rhel-9.10.log`](logs/greenboot-ostree_rhel-9.10.log) | rollback verified; `ok=91 changed=32 failed=1` (pre-existing `FALLBACK BOOT DETECTED!` assertion, identical to `rhel-9-9-ostree` in CI) |
| [`greenboot-ostree_rhel-9.10_MAIN-BASELINE-unsupported-distro.log`](logs/greenboot-ostree_rhel-9.10_MAIN-BASELINE-unsupported-distro.log) | baseline on `main` (`59667f6`) — exits with `unsupported distro: rhel-9.10` |

Credentials are redacted: the test scripts run `podman login` under `set -x`, so
`QUAY_PASSWORD` and `STAGE_REDHAT_IO_TOKEN` appeared in the raw output and have
been replaced with `<REDACTED-...>` placeholders.
