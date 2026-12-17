# sandbox_telemetry_parse — 2026-12-17 05:58:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4429883 lines=9635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4319 |
| `process_role_sample` | 4319 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4319} |
| `chromeGpuPssKb` | {'int': 4319} |
| `chromeOtherPssKb` | {'int': 4319} |
| `chromeProcesses` | {'int': 4319} |
| `chromeProfiles` | {'int': 4319} |
| `chromeRendererMaxPssKb` | {'int': 4319} |
| `chromeRendererPssKb` | {'int': 4319} |
| `chromeRenderers` | {'int': 4319} |
| `chromeTabs` | {'int': 4319} |
| `chromeTabsProbedProfiles` | {'int': 4319} |
| `chromeUtilityPssKb` | {'int': 4319} |
| `desktopPssKb` | {'int': 4319} |
| `hostPssKb` | {'int': 4319} |
| `kind` | {'str': 4319} |
| `memAvailableKb` | {'int': 4319} |
| `memTotalKb` | {'int': 4319} |
| `otherPssKb` | {'int': 4319} |
| `processes` | {'int': 4319} |
| `pssFallbackProcesses` | {'int': 4319} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4319} |
| `boundedLogPssKb` | {'int': 4319} |
| `boxNodeOtherPssKb` | {'int': 4319} |
| `cookiePersistPssKb` | {'int': 4319} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4319} |
| `execDaemonWindowProcesses` | {'int': 4319} |
| `execDaemonWindowPssKb` | {'int': 4319} |
| `kind` | {'str': 4319} |
| `playwrightServerPssKb` | {'int': 4319} |
| `playwrightWorkerPssKb` | {'int': 4319} |
| `sandHostPssKb` | {'int': 4319} |
| `sessionSyncPssKb` | {'int': 4319} |
| `supervisorPssKb` | {'int': 4319} |
| `uaGovernorPssKb` | {'int': 4319} |
| `unrecognizedNodeProcesses` | {'int': 4319} |
| `unrecognizedNodePssKb` | {'int': 4319} |
| `webBotAuthPssKb` | {'int': 4319} |
| `windowRouterPssKb` | {'int': 4319} |
| `xfcePanelPssKb` | {'int': 4319} |
| `xvfbPssKb` | {'int': 4319} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4319 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
