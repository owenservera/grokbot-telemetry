# sandbox_telemetry_parse — 2026-12-17 20:39:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5107167 lines=11089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4979 |
| `process_role_sample` | 4979 |
| `store_fuse_start` | 1121 |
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
| `chromeBrowserPssKb` | {'int': 4979} |
| `chromeGpuPssKb` | {'int': 4979} |
| `chromeOtherPssKb` | {'int': 4979} |
| `chromeProcesses` | {'int': 4979} |
| `chromeProfiles` | {'int': 4979} |
| `chromeRendererMaxPssKb` | {'int': 4979} |
| `chromeRendererPssKb` | {'int': 4979} |
| `chromeRenderers` | {'int': 4979} |
| `chromeTabs` | {'int': 4979} |
| `chromeTabsProbedProfiles` | {'int': 4979} |
| `chromeUtilityPssKb` | {'int': 4979} |
| `desktopPssKb` | {'int': 4979} |
| `hostPssKb` | {'int': 4979} |
| `kind` | {'str': 4979} |
| `memAvailableKb` | {'int': 4979} |
| `memTotalKb` | {'int': 4979} |
| `otherPssKb` | {'int': 4979} |
| `processes` | {'int': 4979} |
| `pssFallbackProcesses` | {'int': 4979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4979} |
| `boundedLogPssKb` | {'int': 4979} |
| `boxNodeOtherPssKb` | {'int': 4979} |
| `cookiePersistPssKb` | {'int': 4979} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4979} |
| `execDaemonWindowProcesses` | {'int': 4979} |
| `execDaemonWindowPssKb` | {'int': 4979} |
| `kind` | {'str': 4979} |
| `playwrightServerPssKb` | {'int': 4979} |
| `playwrightWorkerPssKb` | {'int': 4979} |
| `sandHostPssKb` | {'int': 4979} |
| `sessionSyncPssKb` | {'int': 4979} |
| `supervisorPssKb` | {'int': 4979} |
| `uaGovernorPssKb` | {'int': 4979} |
| `unrecognizedNodeProcesses` | {'int': 4979} |
| `unrecognizedNodePssKb` | {'int': 4979} |
| `webBotAuthPssKb` | {'int': 4979} |
| `windowRouterPssKb` | {'int': 4979} |
| `xfcePanelPssKb` | {'int': 4979} |
| `xvfbPssKb` | {'int': 4979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1121} |
| `kind` | {'str': 1121} |
| `source` | {'str': 1121} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
