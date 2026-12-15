# sandbox_telemetry_parse — 2026-12-15 11:50:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2560608 lines=5621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2498 |
| `process_role_sample` | 2498 |
| `store_fuse_start` | 617 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2498} |
| `chromeGpuPssKb` | {'int': 2498} |
| `chromeOtherPssKb` | {'int': 2498} |
| `chromeProcesses` | {'int': 2498} |
| `chromeProfiles` | {'int': 2498} |
| `chromeRendererMaxPssKb` | {'int': 2498} |
| `chromeRendererPssKb` | {'int': 2498} |
| `chromeRenderers` | {'int': 2498} |
| `chromeTabs` | {'int': 2498} |
| `chromeTabsProbedProfiles` | {'int': 2498} |
| `chromeUtilityPssKb` | {'int': 2498} |
| `desktopPssKb` | {'int': 2498} |
| `hostPssKb` | {'int': 2498} |
| `kind` | {'str': 2498} |
| `memAvailableKb` | {'int': 2498} |
| `memTotalKb` | {'int': 2498} |
| `otherPssKb` | {'int': 2498} |
| `processes` | {'int': 2498} |
| `pssFallbackProcesses` | {'int': 2498} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2498} |
| `boundedLogPssKb` | {'int': 2498} |
| `boxNodeOtherPssKb` | {'int': 2498} |
| `cookiePersistPssKb` | {'int': 2498} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2498} |
| `execDaemonWindowProcesses` | {'int': 2498} |
| `execDaemonWindowPssKb` | {'int': 2498} |
| `kind` | {'str': 2498} |
| `playwrightServerPssKb` | {'int': 2498} |
| `playwrightWorkerPssKb` | {'int': 2498} |
| `sandHostPssKb` | {'int': 2498} |
| `sessionSyncPssKb` | {'int': 2498} |
| `supervisorPssKb` | {'int': 2498} |
| `uaGovernorPssKb` | {'int': 2498} |
| `unrecognizedNodeProcesses` | {'int': 2498} |
| `unrecognizedNodePssKb` | {'int': 2498} |
| `webBotAuthPssKb` | {'int': 2498} |
| `windowRouterPssKb` | {'int': 2498} |
| `xfcePanelPssKb` | {'int': 2498} |
| `xvfbPssKb` | {'int': 2498} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 617} |
| `kind` | {'str': 617} |
| `source` | {'str': 617} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2498 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
