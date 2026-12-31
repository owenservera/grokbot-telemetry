# sandbox_telemetry_parse — 2026-12-31 04:29:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4129743 lines=5878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2665 |
| `process_role_sample` | 2665 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2665} |
| `chromeGpuPssKb` | {'int': 2665} |
| `chromeOtherPssKb` | {'int': 2665} |
| `chromeProcesses` | {'int': 2665} |
| `chromeProfiles` | {'int': 2665} |
| `chromeRendererMaxPssKb` | {'int': 2665} |
| `chromeRendererPssKb` | {'int': 2665} |
| `chromeRenderers` | {'int': 2665} |
| `chromeTabs` | {'int': 2665} |
| `chromeTabsProbedProfiles` | {'int': 2665} |
| `chromeUtilityPssKb` | {'int': 2665} |
| `desktopPssKb` | {'int': 2665} |
| `hostPssKb` | {'int': 2665} |
| `initMode` | {'str': 2665} |
| `kind` | {'str': 2665} |
| `memAvailableKb` | {'int': 2665} |
| `memTotalKb` | {'int': 2665} |
| `memoryTuning` | {'bool': 2665} |
| `otherPssKb` | {'int': 2665} |
| `processes` | {'int': 2665} |
| `pssFallbackProcesses` | {'int': 2665} |
| `pssShmemKb` | {'int': 2665} |
| `shmemKb` | {'int': 2665} |
| `systemdProcesses` | {'int': 2665} |
| `systemdPssKb` | {'int': 2665} |
| `tmpfsDevShmKb` | {'int': 2665} |
| `tmpfsOtherKb` | {'int': 2665} |
| `tmpfsRunKb` | {'int': 2665} |
| `tmpfsRunUserKb` | {'int': 2665} |
| `tmpfsTailnetKb` | {'int': 2665} |
| `tmpfsTotalUsedKb` | {'int': 2665} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2665} |
| `boundedLogPssKb` | {'int': 2665} |
| `boxNodeOtherPssKb` | {'int': 2665} |
| `boxSystemPssKb` | {'int': 2665} |
| `cookiePersistPssKb` | {'int': 2665} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2665} |
| `desktopOtherPssKb` | {'int': 2665} |
| `egressTunnelPssKb` | {'int': 2665} |
| `execDaemonPrimaryPssKb` | {'int': 2665} |
| `execDaemonWindowProcesses` | {'int': 2665} |
| `execDaemonWindowPssKb` | {'int': 2665} |
| `exitWatchPssKb` | {'int': 2665} |
| `kind` | {'str': 2665} |
| `memoryTuning` | {'bool': 2665} |
| `memoryWatchPssKb` | {'int': 2665} |
| `picomPssKb` | {'int': 2665} |
| `playwrightServerPssKb` | {'int': 2665} |
| `playwrightWorkerPssKb` | {'int': 2665} |
| `sandHostPssKb` | {'int': 2665} |
| `sessionSyncPssKb` | {'int': 2665} |
| `storeFusePssKb` | {'int': 2665} |
| `supervisorPssKb` | {'int': 2665} |
| `systemdJournaldPssKb` | {'int': 2665} |
| `systemdOtherPssKb` | {'int': 2665} |
| `trustAnchorsPssKb` | {'int': 2665} |
| `uaGovernorPssKb` | {'int': 2665} |
| `unrecognizedNodeProcesses` | {'int': 2665} |
| `unrecognizedNodePssKb` | {'int': 2665} |
| `unrecognizedOtherPssKb` | {'int': 2665} |
| `webBotAuthPssKb` | {'int': 2665} |
| `websockifyPssKb` | {'int': 2665} |
| `windowRouterPssKb` | {'int': 2665} |
| `x11vncPssKb` | {'int': 2665} |
| `xfcePanelPssKb` | {'int': 2665} |
| `xfwm4PssKb` | {'int': 2665} |
| `xvfbPssKb` | {'int': 2665} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2665 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
