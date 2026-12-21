# sandbox_telemetry_parse — 2026-12-21 19:00:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6824223 lines=14801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6658 |
| `process_role_sample` | 6658 |
| `store_fuse_start` | 1473 |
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
| `chromeBrowserPssKb` | {'int': 6658} |
| `chromeGpuPssKb` | {'int': 6658} |
| `chromeOtherPssKb` | {'int': 6658} |
| `chromeProcesses` | {'int': 6658} |
| `chromeProfiles` | {'int': 6658} |
| `chromeRendererMaxPssKb` | {'int': 6658} |
| `chromeRendererPssKb` | {'int': 6658} |
| `chromeRenderers` | {'int': 6658} |
| `chromeTabs` | {'int': 6658} |
| `chromeTabsProbedProfiles` | {'int': 6658} |
| `chromeUtilityPssKb` | {'int': 6658} |
| `desktopPssKb` | {'int': 6658} |
| `hostPssKb` | {'int': 6658} |
| `kind` | {'str': 6658} |
| `memAvailableKb` | {'int': 6658} |
| `memTotalKb` | {'int': 6658} |
| `otherPssKb` | {'int': 6658} |
| `processes` | {'int': 6658} |
| `pssFallbackProcesses` | {'int': 6658} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6658} |
| `boundedLogPssKb` | {'int': 6658} |
| `boxNodeOtherPssKb` | {'int': 6658} |
| `cookiePersistPssKb` | {'int': 6658} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6658} |
| `execDaemonWindowProcesses` | {'int': 6658} |
| `execDaemonWindowPssKb` | {'int': 6658} |
| `kind` | {'str': 6658} |
| `playwrightServerPssKb` | {'int': 6658} |
| `playwrightWorkerPssKb` | {'int': 6658} |
| `sandHostPssKb` | {'int': 6658} |
| `sessionSyncPssKb` | {'int': 6658} |
| `supervisorPssKb` | {'int': 6658} |
| `uaGovernorPssKb` | {'int': 6658} |
| `unrecognizedNodeProcesses` | {'int': 6658} |
| `unrecognizedNodePssKb` | {'int': 6658} |
| `webBotAuthPssKb` | {'int': 6658} |
| `windowRouterPssKb` | {'int': 6658} |
| `xfcePanelPssKb` | {'int': 6658} |
| `xvfbPssKb` | {'int': 6658} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1473} |
| `kind` | {'str': 1473} |
| `source` | {'str': 1473} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6658 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
