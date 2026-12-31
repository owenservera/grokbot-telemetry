# sandbox_telemetry_parse — 2026-12-31 11:38:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4597557 lines=6541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2967 |
| `process_role_sample` | 2967 |
| `store_fuse_start` | 595 |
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
| `chromeBrowserPssKb` | {'int': 2967} |
| `chromeGpuPssKb` | {'int': 2967} |
| `chromeOtherPssKb` | {'int': 2967} |
| `chromeProcesses` | {'int': 2967} |
| `chromeProfiles` | {'int': 2967} |
| `chromeRendererMaxPssKb` | {'int': 2967} |
| `chromeRendererPssKb` | {'int': 2967} |
| `chromeRenderers` | {'int': 2967} |
| `chromeTabs` | {'int': 2967} |
| `chromeTabsProbedProfiles` | {'int': 2967} |
| `chromeUtilityPssKb` | {'int': 2967} |
| `desktopPssKb` | {'int': 2967} |
| `hostPssKb` | {'int': 2967} |
| `initMode` | {'str': 2967} |
| `kind` | {'str': 2967} |
| `memAvailableKb` | {'int': 2967} |
| `memTotalKb` | {'int': 2967} |
| `memoryTuning` | {'bool': 2967} |
| `otherPssKb` | {'int': 2967} |
| `processes` | {'int': 2967} |
| `pssFallbackProcesses` | {'int': 2967} |
| `pssShmemKb` | {'int': 2967} |
| `shmemKb` | {'int': 2967} |
| `systemdProcesses` | {'int': 2967} |
| `systemdPssKb` | {'int': 2967} |
| `tmpfsDevShmKb` | {'int': 2967} |
| `tmpfsOtherKb` | {'int': 2967} |
| `tmpfsRunKb` | {'int': 2967} |
| `tmpfsRunUserKb` | {'int': 2967} |
| `tmpfsTailnetKb` | {'int': 2967} |
| `tmpfsTotalUsedKb` | {'int': 2967} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2967} |
| `boundedLogPssKb` | {'int': 2967} |
| `boxNodeOtherPssKb` | {'int': 2967} |
| `boxSystemPssKb` | {'int': 2967} |
| `cookiePersistPssKb` | {'int': 2967} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2967} |
| `desktopOtherPssKb` | {'int': 2967} |
| `egressTunnelPssKb` | {'int': 2967} |
| `execDaemonPrimaryPssKb` | {'int': 2967} |
| `execDaemonWindowProcesses` | {'int': 2967} |
| `execDaemonWindowPssKb` | {'int': 2967} |
| `exitWatchPssKb` | {'int': 2967} |
| `kind` | {'str': 2967} |
| `memoryTuning` | {'bool': 2967} |
| `memoryWatchPssKb` | {'int': 2967} |
| `picomPssKb` | {'int': 2967} |
| `playwrightServerPssKb` | {'int': 2967} |
| `playwrightWorkerPssKb` | {'int': 2967} |
| `sandHostPssKb` | {'int': 2967} |
| `sessionSyncPssKb` | {'int': 2967} |
| `storeFusePssKb` | {'int': 2967} |
| `supervisorPssKb` | {'int': 2967} |
| `systemdJournaldPssKb` | {'int': 2967} |
| `systemdOtherPssKb` | {'int': 2967} |
| `trustAnchorsPssKb` | {'int': 2967} |
| `uaGovernorPssKb` | {'int': 2967} |
| `unrecognizedNodeProcesses` | {'int': 2967} |
| `unrecognizedNodePssKb` | {'int': 2967} |
| `unrecognizedOtherPssKb` | {'int': 2967} |
| `webBotAuthPssKb` | {'int': 2967} |
| `websockifyPssKb` | {'int': 2967} |
| `windowRouterPssKb` | {'int': 2967} |
| `x11vncPssKb` | {'int': 2967} |
| `xfcePanelPssKb` | {'int': 2967} |
| `xfwm4PssKb` | {'int': 2967} |
| `xvfbPssKb` | {'int': 2967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 595} |
| `kind` | {'str': 595} |
| `source` | {'str': 595} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2967 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
