# sandbox_telemetry_parse — 2026-12-21 20:10:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6871162 lines=14902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6704 |
| `process_role_sample` | 6704 |
| `store_fuse_start` | 1482 |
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
| `chromeBrowserPssKb` | {'int': 6704} |
| `chromeGpuPssKb` | {'int': 6704} |
| `chromeOtherPssKb` | {'int': 6704} |
| `chromeProcesses` | {'int': 6704} |
| `chromeProfiles` | {'int': 6704} |
| `chromeRendererMaxPssKb` | {'int': 6704} |
| `chromeRendererPssKb` | {'int': 6704} |
| `chromeRenderers` | {'int': 6704} |
| `chromeTabs` | {'int': 6704} |
| `chromeTabsProbedProfiles` | {'int': 6704} |
| `chromeUtilityPssKb` | {'int': 6704} |
| `desktopPssKb` | {'int': 6704} |
| `hostPssKb` | {'int': 6704} |
| `kind` | {'str': 6704} |
| `memAvailableKb` | {'int': 6704} |
| `memTotalKb` | {'int': 6704} |
| `otherPssKb` | {'int': 6704} |
| `processes` | {'int': 6704} |
| `pssFallbackProcesses` | {'int': 6704} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6704} |
| `boundedLogPssKb` | {'int': 6704} |
| `boxNodeOtherPssKb` | {'int': 6704} |
| `cookiePersistPssKb` | {'int': 6704} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6704} |
| `execDaemonWindowProcesses` | {'int': 6704} |
| `execDaemonWindowPssKb` | {'int': 6704} |
| `kind` | {'str': 6704} |
| `playwrightServerPssKb` | {'int': 6704} |
| `playwrightWorkerPssKb` | {'int': 6704} |
| `sandHostPssKb` | {'int': 6704} |
| `sessionSyncPssKb` | {'int': 6704} |
| `supervisorPssKb` | {'int': 6704} |
| `uaGovernorPssKb` | {'int': 6704} |
| `unrecognizedNodeProcesses` | {'int': 6704} |
| `unrecognizedNodePssKb` | {'int': 6704} |
| `webBotAuthPssKb` | {'int': 6704} |
| `windowRouterPssKb` | {'int': 6704} |
| `xfcePanelPssKb` | {'int': 6704} |
| `xvfbPssKb` | {'int': 6704} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1482} |
| `kind` | {'str': 1482} |
| `source` | {'str': 1482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6704 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
