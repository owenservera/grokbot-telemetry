# sandbox_telemetry_parse — 2026-12-31 18:55:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5051341 lines=7203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3259 |
| `process_role_sample` | 3259 |
| `store_fuse_start` | 673 |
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
| `chromeBrowserPssKb` | {'int': 3259} |
| `chromeGpuPssKb` | {'int': 3259} |
| `chromeOtherPssKb` | {'int': 3259} |
| `chromeProcesses` | {'int': 3259} |
| `chromeProfiles` | {'int': 3259} |
| `chromeRendererMaxPssKb` | {'int': 3259} |
| `chromeRendererPssKb` | {'int': 3259} |
| `chromeRenderers` | {'int': 3259} |
| `chromeTabs` | {'int': 3259} |
| `chromeTabsProbedProfiles` | {'int': 3259} |
| `chromeUtilityPssKb` | {'int': 3259} |
| `desktopPssKb` | {'int': 3259} |
| `hostPssKb` | {'int': 3259} |
| `initMode` | {'str': 3259} |
| `kind` | {'str': 3259} |
| `memAvailableKb` | {'int': 3259} |
| `memTotalKb` | {'int': 3259} |
| `memoryTuning` | {'bool': 3259} |
| `otherPssKb` | {'int': 3259} |
| `processes` | {'int': 3259} |
| `pssFallbackProcesses` | {'int': 3259} |
| `pssShmemKb` | {'int': 3259} |
| `shmemKb` | {'int': 3259} |
| `systemdProcesses` | {'int': 3259} |
| `systemdPssKb` | {'int': 3259} |
| `tmpfsDevShmKb` | {'int': 3259} |
| `tmpfsOtherKb` | {'int': 3259} |
| `tmpfsRunKb` | {'int': 3259} |
| `tmpfsRunUserKb` | {'int': 3259} |
| `tmpfsTailnetKb` | {'int': 3259} |
| `tmpfsTotalUsedKb` | {'int': 3259} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3259} |
| `boundedLogPssKb` | {'int': 3259} |
| `boxNodeOtherPssKb` | {'int': 3259} |
| `boxSystemPssKb` | {'int': 3259} |
| `cookiePersistPssKb` | {'int': 3259} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3259} |
| `desktopOtherPssKb` | {'int': 3259} |
| `egressTunnelPssKb` | {'int': 3259} |
| `execDaemonPrimaryPssKb` | {'int': 3259} |
| `execDaemonWindowProcesses` | {'int': 3259} |
| `execDaemonWindowPssKb` | {'int': 3259} |
| `exitWatchPssKb` | {'int': 3259} |
| `kind` | {'str': 3259} |
| `memoryTuning` | {'bool': 3259} |
| `memoryWatchPssKb` | {'int': 3259} |
| `picomPssKb` | {'int': 3259} |
| `playwrightServerPssKb` | {'int': 3259} |
| `playwrightWorkerPssKb` | {'int': 3259} |
| `sandHostPssKb` | {'int': 3259} |
| `sessionSyncPssKb` | {'int': 3259} |
| `storeFusePssKb` | {'int': 3259} |
| `supervisorPssKb` | {'int': 3259} |
| `systemdJournaldPssKb` | {'int': 3259} |
| `systemdOtherPssKb` | {'int': 3259} |
| `trustAnchorsPssKb` | {'int': 3259} |
| `uaGovernorPssKb` | {'int': 3259} |
| `unrecognizedNodeProcesses` | {'int': 3259} |
| `unrecognizedNodePssKb` | {'int': 3259} |
| `unrecognizedOtherPssKb` | {'int': 3259} |
| `webBotAuthPssKb` | {'int': 3259} |
| `websockifyPssKb` | {'int': 3259} |
| `windowRouterPssKb` | {'int': 3259} |
| `x11vncPssKb` | {'int': 3259} |
| `xfcePanelPssKb` | {'int': 3259} |
| `xfwm4PssKb` | {'int': 3259} |
| `xvfbPssKb` | {'int': 3259} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 673} |
| `kind` | {'str': 673} |
| `source` | {'str': 673} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3259 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
