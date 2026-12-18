# sandbox_telemetry_parse — 2026-12-18 21:15:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6147803 lines=13343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5996 |
| `process_role_sample` | 5996 |
| `store_fuse_start` | 1341 |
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
| `chromeBrowserPssKb` | {'int': 5996} |
| `chromeGpuPssKb` | {'int': 5996} |
| `chromeOtherPssKb` | {'int': 5996} |
| `chromeProcesses` | {'int': 5996} |
| `chromeProfiles` | {'int': 5996} |
| `chromeRendererMaxPssKb` | {'int': 5996} |
| `chromeRendererPssKb` | {'int': 5996} |
| `chromeRenderers` | {'int': 5996} |
| `chromeTabs` | {'int': 5996} |
| `chromeTabsProbedProfiles` | {'int': 5996} |
| `chromeUtilityPssKb` | {'int': 5996} |
| `desktopPssKb` | {'int': 5996} |
| `hostPssKb` | {'int': 5996} |
| `kind` | {'str': 5996} |
| `memAvailableKb` | {'int': 5996} |
| `memTotalKb` | {'int': 5996} |
| `otherPssKb` | {'int': 5996} |
| `processes` | {'int': 5996} |
| `pssFallbackProcesses` | {'int': 5996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5996} |
| `boundedLogPssKb` | {'int': 5996} |
| `boxNodeOtherPssKb` | {'int': 5996} |
| `cookiePersistPssKb` | {'int': 5996} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5996} |
| `execDaemonWindowProcesses` | {'int': 5996} |
| `execDaemonWindowPssKb` | {'int': 5996} |
| `kind` | {'str': 5996} |
| `playwrightServerPssKb` | {'int': 5996} |
| `playwrightWorkerPssKb` | {'int': 5996} |
| `sandHostPssKb` | {'int': 5996} |
| `sessionSyncPssKb` | {'int': 5996} |
| `supervisorPssKb` | {'int': 5996} |
| `uaGovernorPssKb` | {'int': 5996} |
| `unrecognizedNodeProcesses` | {'int': 5996} |
| `unrecognizedNodePssKb` | {'int': 5996} |
| `webBotAuthPssKb` | {'int': 5996} |
| `windowRouterPssKb` | {'int': 5996} |
| `xfcePanelPssKb` | {'int': 5996} |
| `xvfbPssKb` | {'int': 5996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1341} |
| `kind` | {'str': 1341} |
| `source` | {'str': 1341} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
