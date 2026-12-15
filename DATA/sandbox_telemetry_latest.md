# sandbox_telemetry_parse — 2026-12-15 12:35:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2590503 lines=5687
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2527 |
| `process_role_sample` | 2527 |
| `store_fuse_start` | 625 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2527} |
| `chromeGpuPssKb` | {'int': 2527} |
| `chromeOtherPssKb` | {'int': 2527} |
| `chromeProcesses` | {'int': 2527} |
| `chromeProfiles` | {'int': 2527} |
| `chromeRendererMaxPssKb` | {'int': 2527} |
| `chromeRendererPssKb` | {'int': 2527} |
| `chromeRenderers` | {'int': 2527} |
| `chromeTabs` | {'int': 2527} |
| `chromeTabsProbedProfiles` | {'int': 2527} |
| `chromeUtilityPssKb` | {'int': 2527} |
| `desktopPssKb` | {'int': 2527} |
| `hostPssKb` | {'int': 2527} |
| `kind` | {'str': 2527} |
| `memAvailableKb` | {'int': 2527} |
| `memTotalKb` | {'int': 2527} |
| `otherPssKb` | {'int': 2527} |
| `processes` | {'int': 2527} |
| `pssFallbackProcesses` | {'int': 2527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2527} |
| `boundedLogPssKb` | {'int': 2527} |
| `boxNodeOtherPssKb` | {'int': 2527} |
| `cookiePersistPssKb` | {'int': 2527} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2527} |
| `execDaemonWindowProcesses` | {'int': 2527} |
| `execDaemonWindowPssKb` | {'int': 2527} |
| `kind` | {'str': 2527} |
| `playwrightServerPssKb` | {'int': 2527} |
| `playwrightWorkerPssKb` | {'int': 2527} |
| `sandHostPssKb` | {'int': 2527} |
| `sessionSyncPssKb` | {'int': 2527} |
| `supervisorPssKb` | {'int': 2527} |
| `uaGovernorPssKb` | {'int': 2527} |
| `unrecognizedNodeProcesses` | {'int': 2527} |
| `unrecognizedNodePssKb` | {'int': 2527} |
| `webBotAuthPssKb` | {'int': 2527} |
| `windowRouterPssKb` | {'int': 2527} |
| `xfcePanelPssKb` | {'int': 2527} |
| `xvfbPssKb` | {'int': 2527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 625} |
| `kind` | {'str': 625} |
| `source` | {'str': 625} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
