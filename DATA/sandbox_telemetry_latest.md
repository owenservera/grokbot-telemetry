# sandbox_telemetry_parse — 2026-12-16 17:51:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3875566 lines=8445
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3779 |
| `process_role_sample` | 3779 |
| `store_fuse_start` | 877 |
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
| `chromeBrowserPssKb` | {'int': 3779} |
| `chromeGpuPssKb` | {'int': 3779} |
| `chromeOtherPssKb` | {'int': 3779} |
| `chromeProcesses` | {'int': 3779} |
| `chromeProfiles` | {'int': 3779} |
| `chromeRendererMaxPssKb` | {'int': 3779} |
| `chromeRendererPssKb` | {'int': 3779} |
| `chromeRenderers` | {'int': 3779} |
| `chromeTabs` | {'int': 3779} |
| `chromeTabsProbedProfiles` | {'int': 3779} |
| `chromeUtilityPssKb` | {'int': 3779} |
| `desktopPssKb` | {'int': 3779} |
| `hostPssKb` | {'int': 3779} |
| `kind` | {'str': 3779} |
| `memAvailableKb` | {'int': 3779} |
| `memTotalKb` | {'int': 3779} |
| `otherPssKb` | {'int': 3779} |
| `processes` | {'int': 3779} |
| `pssFallbackProcesses` | {'int': 3779} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3779} |
| `boundedLogPssKb` | {'int': 3779} |
| `boxNodeOtherPssKb` | {'int': 3779} |
| `cookiePersistPssKb` | {'int': 3779} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3779} |
| `execDaemonWindowProcesses` | {'int': 3779} |
| `execDaemonWindowPssKb` | {'int': 3779} |
| `kind` | {'str': 3779} |
| `playwrightServerPssKb` | {'int': 3779} |
| `playwrightWorkerPssKb` | {'int': 3779} |
| `sandHostPssKb` | {'int': 3779} |
| `sessionSyncPssKb` | {'int': 3779} |
| `supervisorPssKb` | {'int': 3779} |
| `uaGovernorPssKb` | {'int': 3779} |
| `unrecognizedNodeProcesses` | {'int': 3779} |
| `unrecognizedNodePssKb` | {'int': 3779} |
| `webBotAuthPssKb` | {'int': 3779} |
| `windowRouterPssKb` | {'int': 3779} |
| `xfcePanelPssKb` | {'int': 3779} |
| `xvfbPssKb` | {'int': 3779} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 877} |
| `kind` | {'str': 877} |
| `source` | {'str': 877} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3779 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
