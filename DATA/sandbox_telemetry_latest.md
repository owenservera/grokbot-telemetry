# sandbox_telemetry_parse — 2026-12-29 03:55:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=918367 lines=1316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 592 |
| `process_role_sample` | 592 |
| `store_fuse_start` | 124 |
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
| `chromeBrowserPssKb` | {'int': 592} |
| `chromeGpuPssKb` | {'int': 592} |
| `chromeOtherPssKb` | {'int': 592} |
| `chromeProcesses` | {'int': 592} |
| `chromeProfiles` | {'int': 592} |
| `chromeRendererMaxPssKb` | {'int': 592} |
| `chromeRendererPssKb` | {'int': 592} |
| `chromeRenderers` | {'int': 592} |
| `chromeTabs` | {'int': 592} |
| `chromeTabsProbedProfiles` | {'int': 592} |
| `chromeUtilityPssKb` | {'int': 592} |
| `desktopPssKb` | {'int': 592} |
| `hostPssKb` | {'int': 592} |
| `initMode` | {'str': 592} |
| `kind` | {'str': 592} |
| `memAvailableKb` | {'int': 592} |
| `memTotalKb` | {'int': 592} |
| `memoryTuning` | {'bool': 592} |
| `otherPssKb` | {'int': 592} |
| `processes` | {'int': 592} |
| `pssFallbackProcesses` | {'int': 592} |
| `pssShmemKb` | {'int': 592} |
| `shmemKb` | {'int': 592} |
| `systemdProcesses` | {'int': 592} |
| `systemdPssKb` | {'int': 592} |
| `tmpfsDevShmKb` | {'int': 592} |
| `tmpfsOtherKb` | {'int': 592} |
| `tmpfsRunKb` | {'int': 592} |
| `tmpfsRunUserKb` | {'int': 592} |
| `tmpfsTailnetKb` | {'int': 592} |
| `tmpfsTotalUsedKb` | {'int': 592} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 592} |
| `boundedLogPssKb` | {'int': 592} |
| `boxNodeOtherPssKb` | {'int': 592} |
| `boxSystemPssKb` | {'int': 592} |
| `cookiePersistPssKb` | {'int': 592} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 592} |
| `desktopOtherPssKb` | {'int': 592} |
| `egressTunnelPssKb` | {'int': 592} |
| `execDaemonPrimaryPssKb` | {'int': 592} |
| `execDaemonWindowProcesses` | {'int': 592} |
| `execDaemonWindowPssKb` | {'int': 592} |
| `exitWatchPssKb` | {'int': 592} |
| `kind` | {'str': 592} |
| `memoryTuning` | {'bool': 592} |
| `memoryWatchPssKb` | {'int': 592} |
| `picomPssKb` | {'int': 592} |
| `playwrightServerPssKb` | {'int': 592} |
| `playwrightWorkerPssKb` | {'int': 592} |
| `sandHostPssKb` | {'int': 592} |
| `sessionSyncPssKb` | {'int': 592} |
| `storeFusePssKb` | {'int': 592} |
| `supervisorPssKb` | {'int': 592} |
| `systemdJournaldPssKb` | {'int': 592} |
| `systemdOtherPssKb` | {'int': 592} |
| `trustAnchorsPssKb` | {'int': 592} |
| `uaGovernorPssKb` | {'int': 592} |
| `unrecognizedNodeProcesses` | {'int': 592} |
| `unrecognizedNodePssKb` | {'int': 592} |
| `unrecognizedOtherPssKb` | {'int': 592} |
| `webBotAuthPssKb` | {'int': 592} |
| `websockifyPssKb` | {'int': 592} |
| `windowRouterPssKb` | {'int': 592} |
| `x11vncPssKb` | {'int': 592} |
| `xfcePanelPssKb` | {'int': 592} |
| `xfwm4PssKb` | {'int': 592} |
| `xvfbPssKb` | {'int': 592} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 124} |
| `kind` | {'str': 124} |
| `source` | {'str': 124} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=592 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
