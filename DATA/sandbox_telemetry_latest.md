# sandbox_telemetry_parse — 2026-12-18 19:28:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6080302 lines=13196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5930 |
| `process_role_sample` | 5930 |
| `store_fuse_start` | 1326 |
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
| `chromeBrowserPssKb` | {'int': 5930} |
| `chromeGpuPssKb` | {'int': 5930} |
| `chromeOtherPssKb` | {'int': 5930} |
| `chromeProcesses` | {'int': 5930} |
| `chromeProfiles` | {'int': 5930} |
| `chromeRendererMaxPssKb` | {'int': 5930} |
| `chromeRendererPssKb` | {'int': 5930} |
| `chromeRenderers` | {'int': 5930} |
| `chromeTabs` | {'int': 5930} |
| `chromeTabsProbedProfiles` | {'int': 5930} |
| `chromeUtilityPssKb` | {'int': 5930} |
| `desktopPssKb` | {'int': 5930} |
| `hostPssKb` | {'int': 5930} |
| `kind` | {'str': 5930} |
| `memAvailableKb` | {'int': 5930} |
| `memTotalKb` | {'int': 5930} |
| `otherPssKb` | {'int': 5930} |
| `processes` | {'int': 5930} |
| `pssFallbackProcesses` | {'int': 5930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5930} |
| `boundedLogPssKb` | {'int': 5930} |
| `boxNodeOtherPssKb` | {'int': 5930} |
| `cookiePersistPssKb` | {'int': 5930} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5930} |
| `execDaemonWindowProcesses` | {'int': 5930} |
| `execDaemonWindowPssKb` | {'int': 5930} |
| `kind` | {'str': 5930} |
| `playwrightServerPssKb` | {'int': 5930} |
| `playwrightWorkerPssKb` | {'int': 5930} |
| `sandHostPssKb` | {'int': 5930} |
| `sessionSyncPssKb` | {'int': 5930} |
| `supervisorPssKb` | {'int': 5930} |
| `uaGovernorPssKb` | {'int': 5930} |
| `unrecognizedNodeProcesses` | {'int': 5930} |
| `unrecognizedNodePssKb` | {'int': 5930} |
| `webBotAuthPssKb` | {'int': 5930} |
| `windowRouterPssKb` | {'int': 5930} |
| `xfcePanelPssKb` | {'int': 5930} |
| `xvfbPssKb` | {'int': 5930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1326} |
| `kind` | {'str': 1326} |
| `source` | {'str': 1326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
