# sandbox_telemetry_parse — 2026-12-21 21:19:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6928088 lines=15022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6760 |
| `process_role_sample` | 6760 |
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
| `chromeBrowserPssKb` | {'int': 6760} |
| `chromeGpuPssKb` | {'int': 6760} |
| `chromeOtherPssKb` | {'int': 6760} |
| `chromeProcesses` | {'int': 6760} |
| `chromeProfiles` | {'int': 6760} |
| `chromeRendererMaxPssKb` | {'int': 6760} |
| `chromeRendererPssKb` | {'int': 6760} |
| `chromeRenderers` | {'int': 6760} |
| `chromeTabs` | {'int': 6760} |
| `chromeTabsProbedProfiles` | {'int': 6760} |
| `chromeUtilityPssKb` | {'int': 6760} |
| `desktopPssKb` | {'int': 6760} |
| `hostPssKb` | {'int': 6760} |
| `kind` | {'str': 6760} |
| `memAvailableKb` | {'int': 6760} |
| `memTotalKb` | {'int': 6760} |
| `otherPssKb` | {'int': 6760} |
| `processes` | {'int': 6760} |
| `pssFallbackProcesses` | {'int': 6760} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6760} |
| `boundedLogPssKb` | {'int': 6760} |
| `boxNodeOtherPssKb` | {'int': 6760} |
| `cookiePersistPssKb` | {'int': 6760} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6760} |
| `execDaemonWindowProcesses` | {'int': 6760} |
| `execDaemonWindowPssKb` | {'int': 6760} |
| `kind` | {'str': 6760} |
| `playwrightServerPssKb` | {'int': 6760} |
| `playwrightWorkerPssKb` | {'int': 6760} |
| `sandHostPssKb` | {'int': 6760} |
| `sessionSyncPssKb` | {'int': 6760} |
| `supervisorPssKb` | {'int': 6760} |
| `uaGovernorPssKb` | {'int': 6760} |
| `unrecognizedNodeProcesses` | {'int': 6760} |
| `unrecognizedNodePssKb` | {'int': 6760} |
| `webBotAuthPssKb` | {'int': 6760} |
| `windowRouterPssKb` | {'int': 6760} |
| `xfcePanelPssKb` | {'int': 6760} |
| `xvfbPssKb` | {'int': 6760} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6760 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
