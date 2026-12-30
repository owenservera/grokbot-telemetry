# sandbox_telemetry_parse — 2026-12-30 16:26:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3349444 lines=4757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2162 |
| `process_role_sample` | 2162 |
| `store_fuse_start` | 425 |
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
| `chromeBrowserPssKb` | {'int': 2162} |
| `chromeGpuPssKb` | {'int': 2162} |
| `chromeOtherPssKb` | {'int': 2162} |
| `chromeProcesses` | {'int': 2162} |
| `chromeProfiles` | {'int': 2162} |
| `chromeRendererMaxPssKb` | {'int': 2162} |
| `chromeRendererPssKb` | {'int': 2162} |
| `chromeRenderers` | {'int': 2162} |
| `chromeTabs` | {'int': 2162} |
| `chromeTabsProbedProfiles` | {'int': 2162} |
| `chromeUtilityPssKb` | {'int': 2162} |
| `desktopPssKb` | {'int': 2162} |
| `hostPssKb` | {'int': 2162} |
| `initMode` | {'str': 2162} |
| `kind` | {'str': 2162} |
| `memAvailableKb` | {'int': 2162} |
| `memTotalKb` | {'int': 2162} |
| `memoryTuning` | {'bool': 2162} |
| `otherPssKb` | {'int': 2162} |
| `processes` | {'int': 2162} |
| `pssFallbackProcesses` | {'int': 2162} |
| `pssShmemKb` | {'int': 2162} |
| `shmemKb` | {'int': 2162} |
| `systemdProcesses` | {'int': 2162} |
| `systemdPssKb` | {'int': 2162} |
| `tmpfsDevShmKb` | {'int': 2162} |
| `tmpfsOtherKb` | {'int': 2162} |
| `tmpfsRunKb` | {'int': 2162} |
| `tmpfsRunUserKb` | {'int': 2162} |
| `tmpfsTailnetKb` | {'int': 2162} |
| `tmpfsTotalUsedKb` | {'int': 2162} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2162} |
| `boundedLogPssKb` | {'int': 2162} |
| `boxNodeOtherPssKb` | {'int': 2162} |
| `boxSystemPssKb` | {'int': 2162} |
| `cookiePersistPssKb` | {'int': 2162} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2162} |
| `desktopOtherPssKb` | {'int': 2162} |
| `egressTunnelPssKb` | {'int': 2162} |
| `execDaemonPrimaryPssKb` | {'int': 2162} |
| `execDaemonWindowProcesses` | {'int': 2162} |
| `execDaemonWindowPssKb` | {'int': 2162} |
| `exitWatchPssKb` | {'int': 2162} |
| `kind` | {'str': 2162} |
| `memoryTuning` | {'bool': 2162} |
| `memoryWatchPssKb` | {'int': 2162} |
| `picomPssKb` | {'int': 2162} |
| `playwrightServerPssKb` | {'int': 2162} |
| `playwrightWorkerPssKb` | {'int': 2162} |
| `sandHostPssKb` | {'int': 2162} |
| `sessionSyncPssKb` | {'int': 2162} |
| `storeFusePssKb` | {'int': 2162} |
| `supervisorPssKb` | {'int': 2162} |
| `systemdJournaldPssKb` | {'int': 2162} |
| `systemdOtherPssKb` | {'int': 2162} |
| `trustAnchorsPssKb` | {'int': 2162} |
| `uaGovernorPssKb` | {'int': 2162} |
| `unrecognizedNodeProcesses` | {'int': 2162} |
| `unrecognizedNodePssKb` | {'int': 2162} |
| `unrecognizedOtherPssKb` | {'int': 2162} |
| `webBotAuthPssKb` | {'int': 2162} |
| `websockifyPssKb` | {'int': 2162} |
| `windowRouterPssKb` | {'int': 2162} |
| `x11vncPssKb` | {'int': 2162} |
| `xfcePanelPssKb` | {'int': 2162} |
| `xfwm4PssKb` | {'int': 2162} |
| `xvfbPssKb` | {'int': 2162} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 425} |
| `kind` | {'str': 425} |
| `source` | {'str': 425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2162 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
