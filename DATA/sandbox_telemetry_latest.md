# sandbox_telemetry_parse — 2026-12-19 01:37:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6339725 lines=13757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6184 |
| `process_role_sample` | 6184 |
| `store_fuse_start` | 1379 |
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
| `chromeBrowserPssKb` | {'int': 6184} |
| `chromeGpuPssKb` | {'int': 6184} |
| `chromeOtherPssKb` | {'int': 6184} |
| `chromeProcesses` | {'int': 6184} |
| `chromeProfiles` | {'int': 6184} |
| `chromeRendererMaxPssKb` | {'int': 6184} |
| `chromeRendererPssKb` | {'int': 6184} |
| `chromeRenderers` | {'int': 6184} |
| `chromeTabs` | {'int': 6184} |
| `chromeTabsProbedProfiles` | {'int': 6184} |
| `chromeUtilityPssKb` | {'int': 6184} |
| `desktopPssKb` | {'int': 6184} |
| `hostPssKb` | {'int': 6184} |
| `kind` | {'str': 6184} |
| `memAvailableKb` | {'int': 6184} |
| `memTotalKb` | {'int': 6184} |
| `otherPssKb` | {'int': 6184} |
| `processes` | {'int': 6184} |
| `pssFallbackProcesses` | {'int': 6184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6184} |
| `boundedLogPssKb` | {'int': 6184} |
| `boxNodeOtherPssKb` | {'int': 6184} |
| `cookiePersistPssKb` | {'int': 6184} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6184} |
| `execDaemonWindowProcesses` | {'int': 6184} |
| `execDaemonWindowPssKb` | {'int': 6184} |
| `kind` | {'str': 6184} |
| `playwrightServerPssKb` | {'int': 6184} |
| `playwrightWorkerPssKb` | {'int': 6184} |
| `sandHostPssKb` | {'int': 6184} |
| `sessionSyncPssKb` | {'int': 6184} |
| `supervisorPssKb` | {'int': 6184} |
| `uaGovernorPssKb` | {'int': 6184} |
| `unrecognizedNodeProcesses` | {'int': 6184} |
| `unrecognizedNodePssKb` | {'int': 6184} |
| `webBotAuthPssKb` | {'int': 6184} |
| `windowRouterPssKb` | {'int': 6184} |
| `xfcePanelPssKb` | {'int': 6184} |
| `xvfbPssKb` | {'int': 6184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1379} |
| `kind` | {'str': 1379} |
| `source` | {'str': 1379} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
