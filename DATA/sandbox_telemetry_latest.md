# sandbox_telemetry_parse — 2026-12-21 21:31:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6940158 lines=15046
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6772 |
| `process_role_sample` | 6772 |
| `store_fuse_start` | 1490 |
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
| `chromeBrowserPssKb` | {'int': 6772} |
| `chromeGpuPssKb` | {'int': 6772} |
| `chromeOtherPssKb` | {'int': 6772} |
| `chromeProcesses` | {'int': 6772} |
| `chromeProfiles` | {'int': 6772} |
| `chromeRendererMaxPssKb` | {'int': 6772} |
| `chromeRendererPssKb` | {'int': 6772} |
| `chromeRenderers` | {'int': 6772} |
| `chromeTabs` | {'int': 6772} |
| `chromeTabsProbedProfiles` | {'int': 6772} |
| `chromeUtilityPssKb` | {'int': 6772} |
| `desktopPssKb` | {'int': 6772} |
| `hostPssKb` | {'int': 6772} |
| `kind` | {'str': 6772} |
| `memAvailableKb` | {'int': 6772} |
| `memTotalKb` | {'int': 6772} |
| `otherPssKb` | {'int': 6772} |
| `processes` | {'int': 6772} |
| `pssFallbackProcesses` | {'int': 6772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6772} |
| `boundedLogPssKb` | {'int': 6772} |
| `boxNodeOtherPssKb` | {'int': 6772} |
| `cookiePersistPssKb` | {'int': 6772} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6772} |
| `execDaemonWindowProcesses` | {'int': 6772} |
| `execDaemonWindowPssKb` | {'int': 6772} |
| `kind` | {'str': 6772} |
| `playwrightServerPssKb` | {'int': 6772} |
| `playwrightWorkerPssKb` | {'int': 6772} |
| `sandHostPssKb` | {'int': 6772} |
| `sessionSyncPssKb` | {'int': 6772} |
| `supervisorPssKb` | {'int': 6772} |
| `uaGovernorPssKb` | {'int': 6772} |
| `unrecognizedNodeProcesses` | {'int': 6772} |
| `unrecognizedNodePssKb` | {'int': 6772} |
| `webBotAuthPssKb` | {'int': 6772} |
| `windowRouterPssKb` | {'int': 6772} |
| `xfcePanelPssKb` | {'int': 6772} |
| `xvfbPssKb` | {'int': 6772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
