# sandbox_telemetry_parse — 2026-12-28 15:51:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=107421 lines=157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 69 |
| `process_role_sample` | 69 |
| `store_fuse_start` | 11 |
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
| `chromeBrowserPssKb` | {'int': 69} |
| `chromeGpuPssKb` | {'int': 69} |
| `chromeOtherPssKb` | {'int': 69} |
| `chromeProcesses` | {'int': 69} |
| `chromeProfiles` | {'int': 69} |
| `chromeRendererMaxPssKb` | {'int': 69} |
| `chromeRendererPssKb` | {'int': 69} |
| `chromeRenderers` | {'int': 69} |
| `chromeTabs` | {'int': 69} |
| `chromeTabsProbedProfiles` | {'int': 69} |
| `chromeUtilityPssKb` | {'int': 69} |
| `desktopPssKb` | {'int': 69} |
| `hostPssKb` | {'int': 69} |
| `initMode` | {'str': 69} |
| `kind` | {'str': 69} |
| `memAvailableKb` | {'int': 69} |
| `memTotalKb` | {'int': 69} |
| `memoryTuning` | {'bool': 69} |
| `otherPssKb` | {'int': 69} |
| `processes` | {'int': 69} |
| `pssFallbackProcesses` | {'int': 69} |
| `pssShmemKb` | {'int': 69} |
| `shmemKb` | {'int': 69} |
| `systemdProcesses` | {'int': 69} |
| `systemdPssKb` | {'int': 69} |
| `tmpfsDevShmKb` | {'int': 69} |
| `tmpfsOtherKb` | {'int': 69} |
| `tmpfsRunKb` | {'int': 69} |
| `tmpfsRunUserKb` | {'int': 69} |
| `tmpfsTailnetKb` | {'int': 69} |
| `tmpfsTotalUsedKb` | {'int': 69} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 69} |
| `boundedLogPssKb` | {'int': 69} |
| `boxNodeOtherPssKb` | {'int': 69} |
| `boxSystemPssKb` | {'int': 69} |
| `cookiePersistPssKb` | {'int': 69} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 69} |
| `desktopOtherPssKb` | {'int': 69} |
| `egressTunnelPssKb` | {'int': 69} |
| `execDaemonPrimaryPssKb` | {'int': 69} |
| `execDaemonWindowProcesses` | {'int': 69} |
| `execDaemonWindowPssKb` | {'int': 69} |
| `exitWatchPssKb` | {'int': 69} |
| `kind` | {'str': 69} |
| `memoryTuning` | {'bool': 69} |
| `memoryWatchPssKb` | {'int': 69} |
| `picomPssKb` | {'int': 69} |
| `playwrightServerPssKb` | {'int': 69} |
| `playwrightWorkerPssKb` | {'int': 69} |
| `sandHostPssKb` | {'int': 69} |
| `sessionSyncPssKb` | {'int': 69} |
| `storeFusePssKb` | {'int': 69} |
| `supervisorPssKb` | {'int': 69} |
| `systemdJournaldPssKb` | {'int': 69} |
| `systemdOtherPssKb` | {'int': 69} |
| `trustAnchorsPssKb` | {'int': 69} |
| `uaGovernorPssKb` | {'int': 69} |
| `unrecognizedNodeProcesses` | {'int': 69} |
| `unrecognizedNodePssKb` | {'int': 69} |
| `unrecognizedOtherPssKb` | {'int': 69} |
| `webBotAuthPssKb` | {'int': 69} |
| `websockifyPssKb` | {'int': 69} |
| `windowRouterPssKb` | {'int': 69} |
| `x11vncPssKb` | {'int': 69} |
| `xfcePanelPssKb` | {'int': 69} |
| `xfwm4PssKb` | {'int': 69} |
| `xvfbPssKb` | {'int': 69} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 11} |
| `kind` | {'str': 11} |
| `source` | {'str': 11} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=69 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
