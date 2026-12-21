# sandbox_telemetry_parse — 2026-12-21 23:50:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7041375 lines=15266
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6871 |
| `process_role_sample` | 6871 |
| `store_fuse_start` | 1512 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6871} |
| `chromeGpuPssKb` | {'int': 6871} |
| `chromeOtherPssKb` | {'int': 6871} |
| `chromeProcesses` | {'int': 6871} |
| `chromeProfiles` | {'int': 6871} |
| `chromeRendererMaxPssKb` | {'int': 6871} |
| `chromeRendererPssKb` | {'int': 6871} |
| `chromeRenderers` | {'int': 6871} |
| `chromeTabs` | {'int': 6871} |
| `chromeTabsProbedProfiles` | {'int': 6871} |
| `chromeUtilityPssKb` | {'int': 6871} |
| `desktopPssKb` | {'int': 6871} |
| `hostPssKb` | {'int': 6871} |
| `kind` | {'str': 6871} |
| `memAvailableKb` | {'int': 6871} |
| `memTotalKb` | {'int': 6871} |
| `otherPssKb` | {'int': 6871} |
| `processes` | {'int': 6871} |
| `pssFallbackProcesses` | {'int': 6871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6871} |
| `boundedLogPssKb` | {'int': 6871} |
| `boxNodeOtherPssKb` | {'int': 6871} |
| `cookiePersistPssKb` | {'int': 6871} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6871} |
| `execDaemonWindowProcesses` | {'int': 6871} |
| `execDaemonWindowPssKb` | {'int': 6871} |
| `kind` | {'str': 6871} |
| `playwrightServerPssKb` | {'int': 6871} |
| `playwrightWorkerPssKb` | {'int': 6871} |
| `sandHostPssKb` | {'int': 6871} |
| `sessionSyncPssKb` | {'int': 6871} |
| `supervisorPssKb` | {'int': 6871} |
| `uaGovernorPssKb` | {'int': 6871} |
| `unrecognizedNodeProcesses` | {'int': 6871} |
| `unrecognizedNodePssKb` | {'int': 6871} |
| `webBotAuthPssKb` | {'int': 6871} |
| `windowRouterPssKb` | {'int': 6871} |
| `xfcePanelPssKb` | {'int': 6871} |
| `xvfbPssKb` | {'int': 6871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1512} |
| `kind` | {'str': 1512} |
| `source` | {'str': 1512} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
