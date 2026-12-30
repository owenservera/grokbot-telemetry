# sandbox_telemetry_parse — 2026-12-30 14:28:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3216187 lines=4568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2076 |
| `process_role_sample` | 2076 |
| `store_fuse_start` | 408 |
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
| `chromeBrowserPssKb` | {'int': 2076} |
| `chromeGpuPssKb` | {'int': 2076} |
| `chromeOtherPssKb` | {'int': 2076} |
| `chromeProcesses` | {'int': 2076} |
| `chromeProfiles` | {'int': 2076} |
| `chromeRendererMaxPssKb` | {'int': 2076} |
| `chromeRendererPssKb` | {'int': 2076} |
| `chromeRenderers` | {'int': 2076} |
| `chromeTabs` | {'int': 2076} |
| `chromeTabsProbedProfiles` | {'int': 2076} |
| `chromeUtilityPssKb` | {'int': 2076} |
| `desktopPssKb` | {'int': 2076} |
| `hostPssKb` | {'int': 2076} |
| `initMode` | {'str': 2076} |
| `kind` | {'str': 2076} |
| `memAvailableKb` | {'int': 2076} |
| `memTotalKb` | {'int': 2076} |
| `memoryTuning` | {'bool': 2076} |
| `otherPssKb` | {'int': 2076} |
| `processes` | {'int': 2076} |
| `pssFallbackProcesses` | {'int': 2076} |
| `pssShmemKb` | {'int': 2076} |
| `shmemKb` | {'int': 2076} |
| `systemdProcesses` | {'int': 2076} |
| `systemdPssKb` | {'int': 2076} |
| `tmpfsDevShmKb` | {'int': 2076} |
| `tmpfsOtherKb` | {'int': 2076} |
| `tmpfsRunKb` | {'int': 2076} |
| `tmpfsRunUserKb` | {'int': 2076} |
| `tmpfsTailnetKb` | {'int': 2076} |
| `tmpfsTotalUsedKb` | {'int': 2076} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2076} |
| `boundedLogPssKb` | {'int': 2076} |
| `boxNodeOtherPssKb` | {'int': 2076} |
| `boxSystemPssKb` | {'int': 2076} |
| `cookiePersistPssKb` | {'int': 2076} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2076} |
| `desktopOtherPssKb` | {'int': 2076} |
| `egressTunnelPssKb` | {'int': 2076} |
| `execDaemonPrimaryPssKb` | {'int': 2076} |
| `execDaemonWindowProcesses` | {'int': 2076} |
| `execDaemonWindowPssKb` | {'int': 2076} |
| `exitWatchPssKb` | {'int': 2076} |
| `kind` | {'str': 2076} |
| `memoryTuning` | {'bool': 2076} |
| `memoryWatchPssKb` | {'int': 2076} |
| `picomPssKb` | {'int': 2076} |
| `playwrightServerPssKb` | {'int': 2076} |
| `playwrightWorkerPssKb` | {'int': 2076} |
| `sandHostPssKb` | {'int': 2076} |
| `sessionSyncPssKb` | {'int': 2076} |
| `storeFusePssKb` | {'int': 2076} |
| `supervisorPssKb` | {'int': 2076} |
| `systemdJournaldPssKb` | {'int': 2076} |
| `systemdOtherPssKb` | {'int': 2076} |
| `trustAnchorsPssKb` | {'int': 2076} |
| `uaGovernorPssKb` | {'int': 2076} |
| `unrecognizedNodeProcesses` | {'int': 2076} |
| `unrecognizedNodePssKb` | {'int': 2076} |
| `unrecognizedOtherPssKb` | {'int': 2076} |
| `webBotAuthPssKb` | {'int': 2076} |
| `websockifyPssKb` | {'int': 2076} |
| `windowRouterPssKb` | {'int': 2076} |
| `x11vncPssKb` | {'int': 2076} |
| `xfcePanelPssKb` | {'int': 2076} |
| `xfwm4PssKb` | {'int': 2076} |
| `xvfbPssKb` | {'int': 2076} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 408} |
| `kind` | {'str': 408} |
| `source` | {'str': 408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2076 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
