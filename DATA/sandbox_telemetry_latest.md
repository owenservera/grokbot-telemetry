# sandbox_telemetry_parse — 2026-12-18 12:29:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5800373 lines=12580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5657 |
| `process_role_sample` | 5657 |
| `store_fuse_start` | 1256 |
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
| `chromeBrowserPssKb` | {'int': 5657} |
| `chromeGpuPssKb` | {'int': 5657} |
| `chromeOtherPssKb` | {'int': 5657} |
| `chromeProcesses` | {'int': 5657} |
| `chromeProfiles` | {'int': 5657} |
| `chromeRendererMaxPssKb` | {'int': 5657} |
| `chromeRendererPssKb` | {'int': 5657} |
| `chromeRenderers` | {'int': 5657} |
| `chromeTabs` | {'int': 5657} |
| `chromeTabsProbedProfiles` | {'int': 5657} |
| `chromeUtilityPssKb` | {'int': 5657} |
| `desktopPssKb` | {'int': 5657} |
| `hostPssKb` | {'int': 5657} |
| `kind` | {'str': 5657} |
| `memAvailableKb` | {'int': 5657} |
| `memTotalKb` | {'int': 5657} |
| `otherPssKb` | {'int': 5657} |
| `processes` | {'int': 5657} |
| `pssFallbackProcesses` | {'int': 5657} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5657} |
| `boundedLogPssKb` | {'int': 5657} |
| `boxNodeOtherPssKb` | {'int': 5657} |
| `cookiePersistPssKb` | {'int': 5657} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5657} |
| `execDaemonWindowProcesses` | {'int': 5657} |
| `execDaemonWindowPssKb` | {'int': 5657} |
| `kind` | {'str': 5657} |
| `playwrightServerPssKb` | {'int': 5657} |
| `playwrightWorkerPssKb` | {'int': 5657} |
| `sandHostPssKb` | {'int': 5657} |
| `sessionSyncPssKb` | {'int': 5657} |
| `supervisorPssKb` | {'int': 5657} |
| `uaGovernorPssKb` | {'int': 5657} |
| `unrecognizedNodeProcesses` | {'int': 5657} |
| `unrecognizedNodePssKb` | {'int': 5657} |
| `webBotAuthPssKb` | {'int': 5657} |
| `windowRouterPssKb` | {'int': 5657} |
| `xfcePanelPssKb` | {'int': 5657} |
| `xvfbPssKb` | {'int': 5657} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1256} |
| `kind` | {'str': 1256} |
| `source` | {'str': 1256} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5657 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
