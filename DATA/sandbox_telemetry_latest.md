# sandbox_telemetry_parse — 2026-12-28 21:42:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=490513 lines=708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 316 |
| `process_role_sample` | 316 |
| `store_fuse_start` | 68 |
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
| `chromeBrowserPssKb` | {'int': 316} |
| `chromeGpuPssKb` | {'int': 316} |
| `chromeOtherPssKb` | {'int': 316} |
| `chromeProcesses` | {'int': 316} |
| `chromeProfiles` | {'int': 316} |
| `chromeRendererMaxPssKb` | {'int': 316} |
| `chromeRendererPssKb` | {'int': 316} |
| `chromeRenderers` | {'int': 316} |
| `chromeTabs` | {'int': 316} |
| `chromeTabsProbedProfiles` | {'int': 316} |
| `chromeUtilityPssKb` | {'int': 316} |
| `desktopPssKb` | {'int': 316} |
| `hostPssKb` | {'int': 316} |
| `initMode` | {'str': 316} |
| `kind` | {'str': 316} |
| `memAvailableKb` | {'int': 316} |
| `memTotalKb` | {'int': 316} |
| `memoryTuning` | {'bool': 316} |
| `otherPssKb` | {'int': 316} |
| `processes` | {'int': 316} |
| `pssFallbackProcesses` | {'int': 316} |
| `pssShmemKb` | {'int': 316} |
| `shmemKb` | {'int': 316} |
| `systemdProcesses` | {'int': 316} |
| `systemdPssKb` | {'int': 316} |
| `tmpfsDevShmKb` | {'int': 316} |
| `tmpfsOtherKb` | {'int': 316} |
| `tmpfsRunKb` | {'int': 316} |
| `tmpfsRunUserKb` | {'int': 316} |
| `tmpfsTailnetKb` | {'int': 316} |
| `tmpfsTotalUsedKb` | {'int': 316} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 316} |
| `boundedLogPssKb` | {'int': 316} |
| `boxNodeOtherPssKb` | {'int': 316} |
| `boxSystemPssKb` | {'int': 316} |
| `cookiePersistPssKb` | {'int': 316} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 316} |
| `desktopOtherPssKb` | {'int': 316} |
| `egressTunnelPssKb` | {'int': 316} |
| `execDaemonPrimaryPssKb` | {'int': 316} |
| `execDaemonWindowProcesses` | {'int': 316} |
| `execDaemonWindowPssKb` | {'int': 316} |
| `exitWatchPssKb` | {'int': 316} |
| `kind` | {'str': 316} |
| `memoryTuning` | {'bool': 316} |
| `memoryWatchPssKb` | {'int': 316} |
| `picomPssKb` | {'int': 316} |
| `playwrightServerPssKb` | {'int': 316} |
| `playwrightWorkerPssKb` | {'int': 316} |
| `sandHostPssKb` | {'int': 316} |
| `sessionSyncPssKb` | {'int': 316} |
| `storeFusePssKb` | {'int': 316} |
| `supervisorPssKb` | {'int': 316} |
| `systemdJournaldPssKb` | {'int': 316} |
| `systemdOtherPssKb` | {'int': 316} |
| `trustAnchorsPssKb` | {'int': 316} |
| `uaGovernorPssKb` | {'int': 316} |
| `unrecognizedNodeProcesses` | {'int': 316} |
| `unrecognizedNodePssKb` | {'int': 316} |
| `unrecognizedOtherPssKb` | {'int': 316} |
| `webBotAuthPssKb` | {'int': 316} |
| `websockifyPssKb` | {'int': 316} |
| `windowRouterPssKb` | {'int': 316} |
| `x11vncPssKb` | {'int': 316} |
| `xfcePanelPssKb` | {'int': 316} |
| `xfwm4PssKb` | {'int': 316} |
| `xvfbPssKb` | {'int': 316} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 68} |
| `kind` | {'str': 68} |
| `source` | {'str': 68} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=316 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
