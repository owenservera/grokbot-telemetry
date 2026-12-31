# sandbox_telemetry_parse — 2026-12-31 22:17:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5268566 lines=7514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3398 |
| `process_role_sample` | 3398 |
| `store_fuse_start` | 706 |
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
| `chromeBrowserPssKb` | {'int': 3398} |
| `chromeGpuPssKb` | {'int': 3398} |
| `chromeOtherPssKb` | {'int': 3398} |
| `chromeProcesses` | {'int': 3398} |
| `chromeProfiles` | {'int': 3398} |
| `chromeRendererMaxPssKb` | {'int': 3398} |
| `chromeRendererPssKb` | {'int': 3398} |
| `chromeRenderers` | {'int': 3398} |
| `chromeTabs` | {'int': 3398} |
| `chromeTabsProbedProfiles` | {'int': 3398} |
| `chromeUtilityPssKb` | {'int': 3398} |
| `desktopPssKb` | {'int': 3398} |
| `hostPssKb` | {'int': 3398} |
| `initMode` | {'str': 3398} |
| `kind` | {'str': 3398} |
| `memAvailableKb` | {'int': 3398} |
| `memTotalKb` | {'int': 3398} |
| `memoryTuning` | {'bool': 3398} |
| `otherPssKb` | {'int': 3398} |
| `processes` | {'int': 3398} |
| `pssFallbackProcesses` | {'int': 3398} |
| `pssShmemKb` | {'int': 3398} |
| `shmemKb` | {'int': 3398} |
| `systemdProcesses` | {'int': 3398} |
| `systemdPssKb` | {'int': 3398} |
| `tmpfsDevShmKb` | {'int': 3398} |
| `tmpfsOtherKb` | {'int': 3398} |
| `tmpfsRunKb` | {'int': 3398} |
| `tmpfsRunUserKb` | {'int': 3398} |
| `tmpfsTailnetKb` | {'int': 3398} |
| `tmpfsTotalUsedKb` | {'int': 3398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3398} |
| `boundedLogPssKb` | {'int': 3398} |
| `boxNodeOtherPssKb` | {'int': 3398} |
| `boxSystemPssKb` | {'int': 3398} |
| `cookiePersistPssKb` | {'int': 3398} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3398} |
| `desktopOtherPssKb` | {'int': 3398} |
| `egressTunnelPssKb` | {'int': 3398} |
| `execDaemonPrimaryPssKb` | {'int': 3398} |
| `execDaemonWindowProcesses` | {'int': 3398} |
| `execDaemonWindowPssKb` | {'int': 3398} |
| `exitWatchPssKb` | {'int': 3398} |
| `kind` | {'str': 3398} |
| `memoryTuning` | {'bool': 3398} |
| `memoryWatchPssKb` | {'int': 3398} |
| `picomPssKb` | {'int': 3398} |
| `playwrightServerPssKb` | {'int': 3398} |
| `playwrightWorkerPssKb` | {'int': 3398} |
| `sandHostPssKb` | {'int': 3398} |
| `sessionSyncPssKb` | {'int': 3398} |
| `storeFusePssKb` | {'int': 3398} |
| `supervisorPssKb` | {'int': 3398} |
| `systemdJournaldPssKb` | {'int': 3398} |
| `systemdOtherPssKb` | {'int': 3398} |
| `trustAnchorsPssKb` | {'int': 3398} |
| `uaGovernorPssKb` | {'int': 3398} |
| `unrecognizedNodeProcesses` | {'int': 3398} |
| `unrecognizedNodePssKb` | {'int': 3398} |
| `unrecognizedOtherPssKb` | {'int': 3398} |
| `webBotAuthPssKb` | {'int': 3398} |
| `websockifyPssKb` | {'int': 3398} |
| `windowRouterPssKb` | {'int': 3398} |
| `x11vncPssKb` | {'int': 3398} |
| `xfcePanelPssKb` | {'int': 3398} |
| `xfwm4PssKb` | {'int': 3398} |
| `xvfbPssKb` | {'int': 3398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 706} |
| `kind` | {'str': 706} |
| `source` | {'str': 706} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
