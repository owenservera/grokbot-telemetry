# sandbox_telemetry_parse — 2026-12-16 10:21:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3534729 lines=7725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3446 |
| `process_role_sample` | 3446 |
| `store_fuse_start` | 823 |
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
| `chromeBrowserPssKb` | {'int': 3446} |
| `chromeGpuPssKb` | {'int': 3446} |
| `chromeOtherPssKb` | {'int': 3446} |
| `chromeProcesses` | {'int': 3446} |
| `chromeProfiles` | {'int': 3446} |
| `chromeRendererMaxPssKb` | {'int': 3446} |
| `chromeRendererPssKb` | {'int': 3446} |
| `chromeRenderers` | {'int': 3446} |
| `chromeTabs` | {'int': 3446} |
| `chromeTabsProbedProfiles` | {'int': 3446} |
| `chromeUtilityPssKb` | {'int': 3446} |
| `desktopPssKb` | {'int': 3446} |
| `hostPssKb` | {'int': 3446} |
| `kind` | {'str': 3446} |
| `memAvailableKb` | {'int': 3446} |
| `memTotalKb` | {'int': 3446} |
| `otherPssKb` | {'int': 3446} |
| `processes` | {'int': 3446} |
| `pssFallbackProcesses` | {'int': 3446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3446} |
| `boundedLogPssKb` | {'int': 3446} |
| `boxNodeOtherPssKb` | {'int': 3446} |
| `cookiePersistPssKb` | {'int': 3446} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3446} |
| `execDaemonWindowProcesses` | {'int': 3446} |
| `execDaemonWindowPssKb` | {'int': 3446} |
| `kind` | {'str': 3446} |
| `playwrightServerPssKb` | {'int': 3446} |
| `playwrightWorkerPssKb` | {'int': 3446} |
| `sandHostPssKb` | {'int': 3446} |
| `sessionSyncPssKb` | {'int': 3446} |
| `supervisorPssKb` | {'int': 3446} |
| `uaGovernorPssKb` | {'int': 3446} |
| `unrecognizedNodeProcesses` | {'int': 3446} |
| `unrecognizedNodePssKb` | {'int': 3446} |
| `webBotAuthPssKb` | {'int': 3446} |
| `windowRouterPssKb` | {'int': 3446} |
| `xfcePanelPssKb` | {'int': 3446} |
| `xvfbPssKb` | {'int': 3446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 823} |
| `kind` | {'str': 823} |
| `source` | {'str': 823} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
