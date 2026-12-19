# sandbox_telemetry_parse — 2026-12-19 02:05:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6362078 lines=13804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6206 |
| `process_role_sample` | 6206 |
| `store_fuse_start` | 1382 |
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
| `chromeBrowserPssKb` | {'int': 6206} |
| `chromeGpuPssKb` | {'int': 6206} |
| `chromeOtherPssKb` | {'int': 6206} |
| `chromeProcesses` | {'int': 6206} |
| `chromeProfiles` | {'int': 6206} |
| `chromeRendererMaxPssKb` | {'int': 6206} |
| `chromeRendererPssKb` | {'int': 6206} |
| `chromeRenderers` | {'int': 6206} |
| `chromeTabs` | {'int': 6206} |
| `chromeTabsProbedProfiles` | {'int': 6206} |
| `chromeUtilityPssKb` | {'int': 6206} |
| `desktopPssKb` | {'int': 6206} |
| `hostPssKb` | {'int': 6206} |
| `kind` | {'str': 6206} |
| `memAvailableKb` | {'int': 6206} |
| `memTotalKb` | {'int': 6206} |
| `otherPssKb` | {'int': 6206} |
| `processes` | {'int': 6206} |
| `pssFallbackProcesses` | {'int': 6206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6206} |
| `boundedLogPssKb` | {'int': 6206} |
| `boxNodeOtherPssKb` | {'int': 6206} |
| `cookiePersistPssKb` | {'int': 6206} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6206} |
| `execDaemonWindowProcesses` | {'int': 6206} |
| `execDaemonWindowPssKb` | {'int': 6206} |
| `kind` | {'str': 6206} |
| `playwrightServerPssKb` | {'int': 6206} |
| `playwrightWorkerPssKb` | {'int': 6206} |
| `sandHostPssKb` | {'int': 6206} |
| `sessionSyncPssKb` | {'int': 6206} |
| `supervisorPssKb` | {'int': 6206} |
| `uaGovernorPssKb` | {'int': 6206} |
| `unrecognizedNodeProcesses` | {'int': 6206} |
| `unrecognizedNodePssKb` | {'int': 6206} |
| `webBotAuthPssKb` | {'int': 6206} |
| `windowRouterPssKb` | {'int': 6206} |
| `xfcePanelPssKb` | {'int': 6206} |
| `xvfbPssKb` | {'int': 6206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1382} |
| `kind` | {'str': 1382} |
| `source` | {'str': 1382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
