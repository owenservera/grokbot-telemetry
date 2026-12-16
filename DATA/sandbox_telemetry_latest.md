# sandbox_telemetry_parse — 2026-12-16 10:49:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3552374 lines=7765
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3463 |
| `process_role_sample` | 3463 |
| `store_fuse_start` | 829 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3463} |
| `chromeGpuPssKb` | {'int': 3463} |
| `chromeOtherPssKb` | {'int': 3463} |
| `chromeProcesses` | {'int': 3463} |
| `chromeProfiles` | {'int': 3463} |
| `chromeRendererMaxPssKb` | {'int': 3463} |
| `chromeRendererPssKb` | {'int': 3463} |
| `chromeRenderers` | {'int': 3463} |
| `chromeTabs` | {'int': 3463} |
| `chromeTabsProbedProfiles` | {'int': 3463} |
| `chromeUtilityPssKb` | {'int': 3463} |
| `desktopPssKb` | {'int': 3463} |
| `hostPssKb` | {'int': 3463} |
| `kind` | {'str': 3463} |
| `memAvailableKb` | {'int': 3463} |
| `memTotalKb` | {'int': 3463} |
| `otherPssKb` | {'int': 3463} |
| `processes` | {'int': 3463} |
| `pssFallbackProcesses` | {'int': 3463} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3463} |
| `boundedLogPssKb` | {'int': 3463} |
| `boxNodeOtherPssKb` | {'int': 3463} |
| `cookiePersistPssKb` | {'int': 3463} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3463} |
| `execDaemonWindowProcesses` | {'int': 3463} |
| `execDaemonWindowPssKb` | {'int': 3463} |
| `kind` | {'str': 3463} |
| `playwrightServerPssKb` | {'int': 3463} |
| `playwrightWorkerPssKb` | {'int': 3463} |
| `sandHostPssKb` | {'int': 3463} |
| `sessionSyncPssKb` | {'int': 3463} |
| `supervisorPssKb` | {'int': 3463} |
| `uaGovernorPssKb` | {'int': 3463} |
| `unrecognizedNodeProcesses` | {'int': 3463} |
| `unrecognizedNodePssKb` | {'int': 3463} |
| `webBotAuthPssKb` | {'int': 3463} |
| `windowRouterPssKb` | {'int': 3463} |
| `xfcePanelPssKb` | {'int': 3463} |
| `xvfbPssKb` | {'int': 3463} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 829} |
| `kind` | {'str': 829} |
| `source` | {'str': 829} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3463 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
