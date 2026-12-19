# sandbox_telemetry_parse — 2026-12-19 05:52:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6524605 lines=14157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6365 |
| `process_role_sample` | 6365 |
| `store_fuse_start` | 1417 |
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
| `chromeBrowserPssKb` | {'int': 6365} |
| `chromeGpuPssKb` | {'int': 6365} |
| `chromeOtherPssKb` | {'int': 6365} |
| `chromeProcesses` | {'int': 6365} |
| `chromeProfiles` | {'int': 6365} |
| `chromeRendererMaxPssKb` | {'int': 6365} |
| `chromeRendererPssKb` | {'int': 6365} |
| `chromeRenderers` | {'int': 6365} |
| `chromeTabs` | {'int': 6365} |
| `chromeTabsProbedProfiles` | {'int': 6365} |
| `chromeUtilityPssKb` | {'int': 6365} |
| `desktopPssKb` | {'int': 6365} |
| `hostPssKb` | {'int': 6365} |
| `kind` | {'str': 6365} |
| `memAvailableKb` | {'int': 6365} |
| `memTotalKb` | {'int': 6365} |
| `otherPssKb` | {'int': 6365} |
| `processes` | {'int': 6365} |
| `pssFallbackProcesses` | {'int': 6365} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6365} |
| `boundedLogPssKb` | {'int': 6365} |
| `boxNodeOtherPssKb` | {'int': 6365} |
| `cookiePersistPssKb` | {'int': 6365} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6365} |
| `execDaemonWindowProcesses` | {'int': 6365} |
| `execDaemonWindowPssKb` | {'int': 6365} |
| `kind` | {'str': 6365} |
| `playwrightServerPssKb` | {'int': 6365} |
| `playwrightWorkerPssKb` | {'int': 6365} |
| `sandHostPssKb` | {'int': 6365} |
| `sessionSyncPssKb` | {'int': 6365} |
| `supervisorPssKb` | {'int': 6365} |
| `uaGovernorPssKb` | {'int': 6365} |
| `unrecognizedNodeProcesses` | {'int': 6365} |
| `unrecognizedNodePssKb` | {'int': 6365} |
| `webBotAuthPssKb` | {'int': 6365} |
| `windowRouterPssKb` | {'int': 6365} |
| `xfcePanelPssKb` | {'int': 6365} |
| `xvfbPssKb` | {'int': 6365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1417} |
| `kind` | {'str': 1417} |
| `source` | {'str': 1417} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6365 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
