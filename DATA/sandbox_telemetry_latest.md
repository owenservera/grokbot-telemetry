# sandbox_telemetry_parse — 2026-12-30 02:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2440170 lines=3468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1575 |
| `process_role_sample` | 1575 |
| `store_fuse_start` | 310 |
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
| `chromeBrowserPssKb` | {'int': 1575} |
| `chromeGpuPssKb` | {'int': 1575} |
| `chromeOtherPssKb` | {'int': 1575} |
| `chromeProcesses` | {'int': 1575} |
| `chromeProfiles` | {'int': 1575} |
| `chromeRendererMaxPssKb` | {'int': 1575} |
| `chromeRendererPssKb` | {'int': 1575} |
| `chromeRenderers` | {'int': 1575} |
| `chromeTabs` | {'int': 1575} |
| `chromeTabsProbedProfiles` | {'int': 1575} |
| `chromeUtilityPssKb` | {'int': 1575} |
| `desktopPssKb` | {'int': 1575} |
| `hostPssKb` | {'int': 1575} |
| `initMode` | {'str': 1575} |
| `kind` | {'str': 1575} |
| `memAvailableKb` | {'int': 1575} |
| `memTotalKb` | {'int': 1575} |
| `memoryTuning` | {'bool': 1575} |
| `otherPssKb` | {'int': 1575} |
| `processes` | {'int': 1575} |
| `pssFallbackProcesses` | {'int': 1575} |
| `pssShmemKb` | {'int': 1575} |
| `shmemKb` | {'int': 1575} |
| `systemdProcesses` | {'int': 1575} |
| `systemdPssKb` | {'int': 1575} |
| `tmpfsDevShmKb` | {'int': 1575} |
| `tmpfsOtherKb` | {'int': 1575} |
| `tmpfsRunKb` | {'int': 1575} |
| `tmpfsRunUserKb` | {'int': 1575} |
| `tmpfsTailnetKb` | {'int': 1575} |
| `tmpfsTotalUsedKb` | {'int': 1575} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1575} |
| `boundedLogPssKb` | {'int': 1575} |
| `boxNodeOtherPssKb` | {'int': 1575} |
| `boxSystemPssKb` | {'int': 1575} |
| `cookiePersistPssKb` | {'int': 1575} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1575} |
| `desktopOtherPssKb` | {'int': 1575} |
| `egressTunnelPssKb` | {'int': 1575} |
| `execDaemonPrimaryPssKb` | {'int': 1575} |
| `execDaemonWindowProcesses` | {'int': 1575} |
| `execDaemonWindowPssKb` | {'int': 1575} |
| `exitWatchPssKb` | {'int': 1575} |
| `kind` | {'str': 1575} |
| `memoryTuning` | {'bool': 1575} |
| `memoryWatchPssKb` | {'int': 1575} |
| `picomPssKb` | {'int': 1575} |
| `playwrightServerPssKb` | {'int': 1575} |
| `playwrightWorkerPssKb` | {'int': 1575} |
| `sandHostPssKb` | {'int': 1575} |
| `sessionSyncPssKb` | {'int': 1575} |
| `storeFusePssKb` | {'int': 1575} |
| `supervisorPssKb` | {'int': 1575} |
| `systemdJournaldPssKb` | {'int': 1575} |
| `systemdOtherPssKb` | {'int': 1575} |
| `trustAnchorsPssKb` | {'int': 1575} |
| `uaGovernorPssKb` | {'int': 1575} |
| `unrecognizedNodeProcesses` | {'int': 1575} |
| `unrecognizedNodePssKb` | {'int': 1575} |
| `unrecognizedOtherPssKb` | {'int': 1575} |
| `webBotAuthPssKb` | {'int': 1575} |
| `websockifyPssKb` | {'int': 1575} |
| `windowRouterPssKb` | {'int': 1575} |
| `x11vncPssKb` | {'int': 1575} |
| `xfcePanelPssKb` | {'int': 1575} |
| `xfwm4PssKb` | {'int': 1575} |
| `xvfbPssKb` | {'int': 1575} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 310} |
| `kind` | {'str': 310} |
| `source` | {'str': 310} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1575 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
