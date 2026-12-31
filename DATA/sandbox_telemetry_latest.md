# sandbox_telemetry_parse — 2026-12-31 01:50:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3963582 lines=5637
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2558 |
| `process_role_sample` | 2558 |
| `store_fuse_start` | 509 |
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
| `chromeBrowserPssKb` | {'int': 2558} |
| `chromeGpuPssKb` | {'int': 2558} |
| `chromeOtherPssKb` | {'int': 2558} |
| `chromeProcesses` | {'int': 2558} |
| `chromeProfiles` | {'int': 2558} |
| `chromeRendererMaxPssKb` | {'int': 2558} |
| `chromeRendererPssKb` | {'int': 2558} |
| `chromeRenderers` | {'int': 2558} |
| `chromeTabs` | {'int': 2558} |
| `chromeTabsProbedProfiles` | {'int': 2558} |
| `chromeUtilityPssKb` | {'int': 2558} |
| `desktopPssKb` | {'int': 2558} |
| `hostPssKb` | {'int': 2558} |
| `initMode` | {'str': 2558} |
| `kind` | {'str': 2558} |
| `memAvailableKb` | {'int': 2558} |
| `memTotalKb` | {'int': 2558} |
| `memoryTuning` | {'bool': 2558} |
| `otherPssKb` | {'int': 2558} |
| `processes` | {'int': 2558} |
| `pssFallbackProcesses` | {'int': 2558} |
| `pssShmemKb` | {'int': 2558} |
| `shmemKb` | {'int': 2558} |
| `systemdProcesses` | {'int': 2558} |
| `systemdPssKb` | {'int': 2558} |
| `tmpfsDevShmKb` | {'int': 2558} |
| `tmpfsOtherKb` | {'int': 2558} |
| `tmpfsRunKb` | {'int': 2558} |
| `tmpfsRunUserKb` | {'int': 2558} |
| `tmpfsTailnetKb` | {'int': 2558} |
| `tmpfsTotalUsedKb` | {'int': 2558} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2558} |
| `boundedLogPssKb` | {'int': 2558} |
| `boxNodeOtherPssKb` | {'int': 2558} |
| `boxSystemPssKb` | {'int': 2558} |
| `cookiePersistPssKb` | {'int': 2558} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2558} |
| `desktopOtherPssKb` | {'int': 2558} |
| `egressTunnelPssKb` | {'int': 2558} |
| `execDaemonPrimaryPssKb` | {'int': 2558} |
| `execDaemonWindowProcesses` | {'int': 2558} |
| `execDaemonWindowPssKb` | {'int': 2558} |
| `exitWatchPssKb` | {'int': 2558} |
| `kind` | {'str': 2558} |
| `memoryTuning` | {'bool': 2558} |
| `memoryWatchPssKb` | {'int': 2558} |
| `picomPssKb` | {'int': 2558} |
| `playwrightServerPssKb` | {'int': 2558} |
| `playwrightWorkerPssKb` | {'int': 2558} |
| `sandHostPssKb` | {'int': 2558} |
| `sessionSyncPssKb` | {'int': 2558} |
| `storeFusePssKb` | {'int': 2558} |
| `supervisorPssKb` | {'int': 2558} |
| `systemdJournaldPssKb` | {'int': 2558} |
| `systemdOtherPssKb` | {'int': 2558} |
| `trustAnchorsPssKb` | {'int': 2558} |
| `uaGovernorPssKb` | {'int': 2558} |
| `unrecognizedNodeProcesses` | {'int': 2558} |
| `unrecognizedNodePssKb` | {'int': 2558} |
| `unrecognizedOtherPssKb` | {'int': 2558} |
| `webBotAuthPssKb` | {'int': 2558} |
| `websockifyPssKb` | {'int': 2558} |
| `windowRouterPssKb` | {'int': 2558} |
| `x11vncPssKb` | {'int': 2558} |
| `xfcePanelPssKb` | {'int': 2558} |
| `xfwm4PssKb` | {'int': 2558} |
| `xvfbPssKb` | {'int': 2558} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 509} |
| `kind` | {'str': 509} |
| `source` | {'str': 509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2558 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
