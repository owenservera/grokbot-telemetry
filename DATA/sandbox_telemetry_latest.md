# sandbox_telemetry_parse — 2026-12-29 16:41:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1760732 lines=2512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1136 |
| `process_role_sample` | 1136 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1136} |
| `chromeGpuPssKb` | {'int': 1136} |
| `chromeOtherPssKb` | {'int': 1136} |
| `chromeProcesses` | {'int': 1136} |
| `chromeProfiles` | {'int': 1136} |
| `chromeRendererMaxPssKb` | {'int': 1136} |
| `chromeRendererPssKb` | {'int': 1136} |
| `chromeRenderers` | {'int': 1136} |
| `chromeTabs` | {'int': 1136} |
| `chromeTabsProbedProfiles` | {'int': 1136} |
| `chromeUtilityPssKb` | {'int': 1136} |
| `desktopPssKb` | {'int': 1136} |
| `hostPssKb` | {'int': 1136} |
| `initMode` | {'str': 1136} |
| `kind` | {'str': 1136} |
| `memAvailableKb` | {'int': 1136} |
| `memTotalKb` | {'int': 1136} |
| `memoryTuning` | {'bool': 1136} |
| `otherPssKb` | {'int': 1136} |
| `processes` | {'int': 1136} |
| `pssFallbackProcesses` | {'int': 1136} |
| `pssShmemKb` | {'int': 1136} |
| `shmemKb` | {'int': 1136} |
| `systemdProcesses` | {'int': 1136} |
| `systemdPssKb` | {'int': 1136} |
| `tmpfsDevShmKb` | {'int': 1136} |
| `tmpfsOtherKb` | {'int': 1136} |
| `tmpfsRunKb` | {'int': 1136} |
| `tmpfsRunUserKb` | {'int': 1136} |
| `tmpfsTailnetKb` | {'int': 1136} |
| `tmpfsTotalUsedKb` | {'int': 1136} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1136} |
| `boundedLogPssKb` | {'int': 1136} |
| `boxNodeOtherPssKb` | {'int': 1136} |
| `boxSystemPssKb` | {'int': 1136} |
| `cookiePersistPssKb` | {'int': 1136} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1136} |
| `desktopOtherPssKb` | {'int': 1136} |
| `egressTunnelPssKb` | {'int': 1136} |
| `execDaemonPrimaryPssKb` | {'int': 1136} |
| `execDaemonWindowProcesses` | {'int': 1136} |
| `execDaemonWindowPssKb` | {'int': 1136} |
| `exitWatchPssKb` | {'int': 1136} |
| `kind` | {'str': 1136} |
| `memoryTuning` | {'bool': 1136} |
| `memoryWatchPssKb` | {'int': 1136} |
| `picomPssKb` | {'int': 1136} |
| `playwrightServerPssKb` | {'int': 1136} |
| `playwrightWorkerPssKb` | {'int': 1136} |
| `sandHostPssKb` | {'int': 1136} |
| `sessionSyncPssKb` | {'int': 1136} |
| `storeFusePssKb` | {'int': 1136} |
| `supervisorPssKb` | {'int': 1136} |
| `systemdJournaldPssKb` | {'int': 1136} |
| `systemdOtherPssKb` | {'int': 1136} |
| `trustAnchorsPssKb` | {'int': 1136} |
| `uaGovernorPssKb` | {'int': 1136} |
| `unrecognizedNodeProcesses` | {'int': 1136} |
| `unrecognizedNodePssKb` | {'int': 1136} |
| `unrecognizedOtherPssKb` | {'int': 1136} |
| `webBotAuthPssKb` | {'int': 1136} |
| `websockifyPssKb` | {'int': 1136} |
| `windowRouterPssKb` | {'int': 1136} |
| `x11vncPssKb` | {'int': 1136} |
| `xfcePanelPssKb` | {'int': 1136} |
| `xfwm4PssKb` | {'int': 1136} |
| `xvfbPssKb` | {'int': 1136} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1136 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
