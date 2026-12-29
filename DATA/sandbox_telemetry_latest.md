# sandbox_telemetry_parse — 2026-12-29 21:08:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2068481 lines=2941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1335 |
| `process_role_sample` | 1335 |
| `store_fuse_start` | 263 |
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
| `chromeBrowserPssKb` | {'int': 1335} |
| `chromeGpuPssKb` | {'int': 1335} |
| `chromeOtherPssKb` | {'int': 1335} |
| `chromeProcesses` | {'int': 1335} |
| `chromeProfiles` | {'int': 1335} |
| `chromeRendererMaxPssKb` | {'int': 1335} |
| `chromeRendererPssKb` | {'int': 1335} |
| `chromeRenderers` | {'int': 1335} |
| `chromeTabs` | {'int': 1335} |
| `chromeTabsProbedProfiles` | {'int': 1335} |
| `chromeUtilityPssKb` | {'int': 1335} |
| `desktopPssKb` | {'int': 1335} |
| `hostPssKb` | {'int': 1335} |
| `initMode` | {'str': 1335} |
| `kind` | {'str': 1335} |
| `memAvailableKb` | {'int': 1335} |
| `memTotalKb` | {'int': 1335} |
| `memoryTuning` | {'bool': 1335} |
| `otherPssKb` | {'int': 1335} |
| `processes` | {'int': 1335} |
| `pssFallbackProcesses` | {'int': 1335} |
| `pssShmemKb` | {'int': 1335} |
| `shmemKb` | {'int': 1335} |
| `systemdProcesses` | {'int': 1335} |
| `systemdPssKb` | {'int': 1335} |
| `tmpfsDevShmKb` | {'int': 1335} |
| `tmpfsOtherKb` | {'int': 1335} |
| `tmpfsRunKb` | {'int': 1335} |
| `tmpfsRunUserKb` | {'int': 1335} |
| `tmpfsTailnetKb` | {'int': 1335} |
| `tmpfsTotalUsedKb` | {'int': 1335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1335} |
| `boundedLogPssKb` | {'int': 1335} |
| `boxNodeOtherPssKb` | {'int': 1335} |
| `boxSystemPssKb` | {'int': 1335} |
| `cookiePersistPssKb` | {'int': 1335} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1335} |
| `desktopOtherPssKb` | {'int': 1335} |
| `egressTunnelPssKb` | {'int': 1335} |
| `execDaemonPrimaryPssKb` | {'int': 1335} |
| `execDaemonWindowProcesses` | {'int': 1335} |
| `execDaemonWindowPssKb` | {'int': 1335} |
| `exitWatchPssKb` | {'int': 1335} |
| `kind` | {'str': 1335} |
| `memoryTuning` | {'bool': 1335} |
| `memoryWatchPssKb` | {'int': 1335} |
| `picomPssKb` | {'int': 1335} |
| `playwrightServerPssKb` | {'int': 1335} |
| `playwrightWorkerPssKb` | {'int': 1335} |
| `sandHostPssKb` | {'int': 1335} |
| `sessionSyncPssKb` | {'int': 1335} |
| `storeFusePssKb` | {'int': 1335} |
| `supervisorPssKb` | {'int': 1335} |
| `systemdJournaldPssKb` | {'int': 1335} |
| `systemdOtherPssKb` | {'int': 1335} |
| `trustAnchorsPssKb` | {'int': 1335} |
| `uaGovernorPssKb` | {'int': 1335} |
| `unrecognizedNodeProcesses` | {'int': 1335} |
| `unrecognizedNodePssKb` | {'int': 1335} |
| `unrecognizedOtherPssKb` | {'int': 1335} |
| `webBotAuthPssKb` | {'int': 1335} |
| `websockifyPssKb` | {'int': 1335} |
| `windowRouterPssKb` | {'int': 1335} |
| `x11vncPssKb` | {'int': 1335} |
| `xfcePanelPssKb` | {'int': 1335} |
| `xfwm4PssKb` | {'int': 1335} |
| `xvfbPssKb` | {'int': 1335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 263} |
| `kind` | {'str': 263} |
| `source` | {'str': 263} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
