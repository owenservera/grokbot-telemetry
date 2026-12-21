# sandbox_telemetry_parse — 2026-12-21 18:50:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6818042 lines=14787
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6652 |
| `process_role_sample` | 6652 |
| `store_fuse_start` | 1471 |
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
| `chromeBrowserPssKb` | {'int': 6652} |
| `chromeGpuPssKb` | {'int': 6652} |
| `chromeOtherPssKb` | {'int': 6652} |
| `chromeProcesses` | {'int': 6652} |
| `chromeProfiles` | {'int': 6652} |
| `chromeRendererMaxPssKb` | {'int': 6652} |
| `chromeRendererPssKb` | {'int': 6652} |
| `chromeRenderers` | {'int': 6652} |
| `chromeTabs` | {'int': 6652} |
| `chromeTabsProbedProfiles` | {'int': 6652} |
| `chromeUtilityPssKb` | {'int': 6652} |
| `desktopPssKb` | {'int': 6652} |
| `hostPssKb` | {'int': 6652} |
| `kind` | {'str': 6652} |
| `memAvailableKb` | {'int': 6652} |
| `memTotalKb` | {'int': 6652} |
| `otherPssKb` | {'int': 6652} |
| `processes` | {'int': 6652} |
| `pssFallbackProcesses` | {'int': 6652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6652} |
| `boundedLogPssKb` | {'int': 6652} |
| `boxNodeOtherPssKb` | {'int': 6652} |
| `cookiePersistPssKb` | {'int': 6652} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6652} |
| `execDaemonWindowProcesses` | {'int': 6652} |
| `execDaemonWindowPssKb` | {'int': 6652} |
| `kind` | {'str': 6652} |
| `playwrightServerPssKb` | {'int': 6652} |
| `playwrightWorkerPssKb` | {'int': 6652} |
| `sandHostPssKb` | {'int': 6652} |
| `sessionSyncPssKb` | {'int': 6652} |
| `supervisorPssKb` | {'int': 6652} |
| `uaGovernorPssKb` | {'int': 6652} |
| `unrecognizedNodeProcesses` | {'int': 6652} |
| `unrecognizedNodePssKb` | {'int': 6652} |
| `webBotAuthPssKb` | {'int': 6652} |
| `windowRouterPssKb` | {'int': 6652} |
| `xfcePanelPssKb` | {'int': 6652} |
| `xvfbPssKb` | {'int': 6652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1471} |
| `kind` | {'str': 1471} |
| `source` | {'str': 1471} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
