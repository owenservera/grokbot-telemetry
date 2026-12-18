# sandbox_telemetry_parse — 2026-12-18 04:32:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5454994 lines=11833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5319 |
| `process_role_sample` | 5319 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5319} |
| `chromeGpuPssKb` | {'int': 5319} |
| `chromeOtherPssKb` | {'int': 5319} |
| `chromeProcesses` | {'int': 5319} |
| `chromeProfiles` | {'int': 5319} |
| `chromeRendererMaxPssKb` | {'int': 5319} |
| `chromeRendererPssKb` | {'int': 5319} |
| `chromeRenderers` | {'int': 5319} |
| `chromeTabs` | {'int': 5319} |
| `chromeTabsProbedProfiles` | {'int': 5319} |
| `chromeUtilityPssKb` | {'int': 5319} |
| `desktopPssKb` | {'int': 5319} |
| `hostPssKb` | {'int': 5319} |
| `kind` | {'str': 5319} |
| `memAvailableKb` | {'int': 5319} |
| `memTotalKb` | {'int': 5319} |
| `otherPssKb` | {'int': 5319} |
| `processes` | {'int': 5319} |
| `pssFallbackProcesses` | {'int': 5319} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5319} |
| `boundedLogPssKb` | {'int': 5319} |
| `boxNodeOtherPssKb` | {'int': 5319} |
| `cookiePersistPssKb` | {'int': 5319} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5319} |
| `execDaemonWindowProcesses` | {'int': 5319} |
| `execDaemonWindowPssKb` | {'int': 5319} |
| `kind` | {'str': 5319} |
| `playwrightServerPssKb` | {'int': 5319} |
| `playwrightWorkerPssKb` | {'int': 5319} |
| `sandHostPssKb` | {'int': 5319} |
| `sessionSyncPssKb` | {'int': 5319} |
| `supervisorPssKb` | {'int': 5319} |
| `uaGovernorPssKb` | {'int': 5319} |
| `unrecognizedNodeProcesses` | {'int': 5319} |
| `unrecognizedNodePssKb` | {'int': 5319} |
| `webBotAuthPssKb` | {'int': 5319} |
| `windowRouterPssKb` | {'int': 5319} |
| `xfcePanelPssKb` | {'int': 5319} |
| `xvfbPssKb` | {'int': 5319} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5319 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
