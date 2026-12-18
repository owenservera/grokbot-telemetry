# sandbox_telemetry_parse — 2026-12-18 23:46:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6260156 lines=13586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6106 |
| `process_role_sample` | 6106 |
| `store_fuse_start` | 1364 |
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
| `chromeBrowserPssKb` | {'int': 6106} |
| `chromeGpuPssKb` | {'int': 6106} |
| `chromeOtherPssKb` | {'int': 6106} |
| `chromeProcesses` | {'int': 6106} |
| `chromeProfiles` | {'int': 6106} |
| `chromeRendererMaxPssKb` | {'int': 6106} |
| `chromeRendererPssKb` | {'int': 6106} |
| `chromeRenderers` | {'int': 6106} |
| `chromeTabs` | {'int': 6106} |
| `chromeTabsProbedProfiles` | {'int': 6106} |
| `chromeUtilityPssKb` | {'int': 6106} |
| `desktopPssKb` | {'int': 6106} |
| `hostPssKb` | {'int': 6106} |
| `kind` | {'str': 6106} |
| `memAvailableKb` | {'int': 6106} |
| `memTotalKb` | {'int': 6106} |
| `otherPssKb` | {'int': 6106} |
| `processes` | {'int': 6106} |
| `pssFallbackProcesses` | {'int': 6106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6106} |
| `boundedLogPssKb` | {'int': 6106} |
| `boxNodeOtherPssKb` | {'int': 6106} |
| `cookiePersistPssKb` | {'int': 6106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6106} |
| `execDaemonWindowProcesses` | {'int': 6106} |
| `execDaemonWindowPssKb` | {'int': 6106} |
| `kind` | {'str': 6106} |
| `playwrightServerPssKb` | {'int': 6106} |
| `playwrightWorkerPssKb` | {'int': 6106} |
| `sandHostPssKb` | {'int': 6106} |
| `sessionSyncPssKb` | {'int': 6106} |
| `supervisorPssKb` | {'int': 6106} |
| `uaGovernorPssKb` | {'int': 6106} |
| `unrecognizedNodeProcesses` | {'int': 6106} |
| `unrecognizedNodePssKb` | {'int': 6106} |
| `webBotAuthPssKb` | {'int': 6106} |
| `windowRouterPssKb` | {'int': 6106} |
| `xfcePanelPssKb` | {'int': 6106} |
| `xvfbPssKb` | {'int': 6106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1364} |
| `kind` | {'str': 1364} |
| `source` | {'str': 1364} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
